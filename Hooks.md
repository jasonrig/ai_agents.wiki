# Hooks

Hooks let you change what happens around tool use without changing every tool function.

Available hooks:

1. `pre_tool_call_hooks`
2. `post_tool_call_hooks`
3. `on_tool_list_hooks`

Pass hooks when you create a collection.

```python
collection = ToolCollectionOpenAI(
    say_hello,
    pre_tool_call_hooks=[...],
    post_tool_call_hooks=[...],
    on_tool_list_hooks=[...],
)
```

All hook arguments are optional.

## Change Arguments Before a Tool Runs

Use `pre_tool_call_hooks` to clean, replace, or add arguments before validation and execution.

```python
from ai_agents.tool import ToolMetadata


def default_name(metadata: ToolMetadata, params: dict[str, object]) -> dict[str, object]:
    if metadata.name == "say_hello" and "name" not in params:
        return {**params, "name": "friend"}
    return params


collection = ToolCollectionOpenAI(
    say_hello,
    pre_tool_call_hooks=[default_name],
)
```

Good uses:

- fill defaults
- normalize provider-specific argument shapes
- strip unsupported keys before validation
- add request context that your tools expect

## Change Results After a Tool Runs

Use `post_tool_call_hooks` to shape the tool result before your application sends it back to the provider.

```python
from ai_agents.tool import ToolMetadata


def wrap_text_result(metadata: ToolMetadata, result: object) -> object:
    if metadata.name == "say_hello":
        return {"message": result}
    return result


collection = ToolCollectionOpenAI(
    say_hello,
    post_tool_call_hooks=[wrap_text_result],
)
```

Good uses:

- convert strings into structured responses
- redact sensitive output
- attach status fields
- normalize return values across tools

## Filter Tools Shown to the Model

Use `on_tool_list_hooks` to choose which tools are advertised by `collection.tools()`.

```python
from ai_agents.tool import ToolEntry


def hide_admin_tools(entries: list[ToolEntry]) -> list[ToolEntry]:
    return [
        entry
        for entry in entries
        if not entry[0].name.startswith("admin_")
    ]


collection = ToolCollectionOpenAI(
    public_search,
    admin_delete_record,
    on_tool_list_hooks=[hide_admin_tools],
)
```

You can also reorder tools:

```python
def prefer_search_first(entries: list[ToolEntry]) -> list[ToolEntry]:
    return sorted(entries, key=lambda entry: entry[0].name != "public_search")
```

Good uses:

- hide tools based on tenant, user, role, or feature flag
- expose only tools relevant to the current request
- order tools so the most relevant ones appear first

Tags are a convenient way to drive this filtering:

```python
def public_tools_only(entries: list[ToolEntry]) -> list[ToolEntry]:
    return [entry for entry in entries if "public" in entry[0].tags]
```

## Inspect Visible Tools

Use `collection.visible_tools()` when application code needs the active tool set after `on_tool_list_hooks` have run.

```python
visible_names = [metadata.name for metadata in collection.visible_tools()]
```

This is useful for:

- building a forced tool-call allowlist
- logging which tools were available for a request
- checking role or tenant policy decisions
- configuring provider-specific tool-choice settings without reading provider schema objects

## Hook Ordering

Hooks run in the order you pass them.

```python
collection = ToolCollectionOpenAI(
    tool_a,
    pre_tool_call_hooks=[
        normalize_arguments,
        add_defaults,
    ],
)
```

Put broad cleanup hooks first and tool-specific hooks later.

## Execution vs Disclosure

Use pre-call and post-call hooks to affect tool execution.

Use tool-list hooks to affect `collection.tools()`, which controls what the model sees.
