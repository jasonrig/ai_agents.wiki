# Hooks

Hooks are configured on `ToolCollection` and apply across providers because they live in the shared base class.

The current hook types are:

1. `pre_tool_call_hooks`
2. `post_tool_call_hooks`
3. `on_tool_list_hooks`

## Hook Constructor Arguments

Hooks are passed when constructing a collection:

```python
collection = ToolCollectionOpenAI(
    say_hello,
    pre_tool_call_hooks=[...],
    post_tool_call_hooks=[...],
    on_tool_list_hooks=[...],
)
```

All hook arguments are optional.

## Pre-Tool-Call Hooks

Pre-call hooks can intercept and replace the raw tool arguments before deserialization and invocation.

Signature:

```python
Callable[[ToolMetadata, RawParameters], RawParameters]
```

Example:

```python
collection = ToolCollectionOpenAI(
    say_hello,
    pre_tool_call_hooks=[
        lambda metadata, params: {"name": "Bob"} if metadata.name == "say_hello" else params
    ],
)
```

This is useful for:

- argument normalization
- default injection
- audit stamping
- provider-specific cleanup before validation

## Post-Tool-Call Hooks

Post-call hooks can intercept and replace the resolved tool result.

Signature:

```python
Callable[[ToolMetadata, FunctionOutput], FunctionOutput]
```

Example:

```python
collection = ToolCollectionOpenAI(
    say_hello,
    post_tool_call_hooks=[
        lambda metadata, result: f"{result} Hooked" if metadata.name == "say_hello" else result
    ],
)
```

These hooks run after the tool result is available, so they apply cleanly to both:

- synchronous tools
- asynchronous tools

Typical uses:

- output normalization
- wrapping plain strings or dicts
- telemetry decoration
- centralized result transformation

## On-Tool-List Hooks

Tool-list hooks operate on the list of tool entries exposed to the LLM.

Signature:

```python
Callable[[list[ToolEntry]], Iterable[ToolEntry]]
```

Example:

```python
collection = ToolCollectionOpenAI(
    say_hello,
    say_goodbye,
    on_tool_list_hooks=[
        lambda entries: [entry for entry in entries if entry[0].name != "say_goodbye"]
    ],
)
```

Another example:

```python
collection = ToolCollectionOpenAI(
    say_hello,
    say_goodbye,
    on_tool_list_hooks=[
        lambda entries: reversed(entries)
    ],
)
```

These hooks are used only through `ToolCollection._tools_for_llm()`, which is what provider adapters call inside `tools()`.

That means:

- the underlying collection registry remains stable
- tool advertisement to the LLM can be filtered or reordered
- provider adapters all share the same disclosure logic

## Hook Ordering

Hooks are applied in the order they are provided.

This matters when:

- one hook depends on changes made by an earlier hook
- you want explicit normalization pipelines

If you need deterministic transformations, make the sequence order part of your design.

## Hook Boundaries

Pre- and post-call hooks affect execution.

Tool-list hooks affect advertisement.

That separation is intentional:

- use call hooks to change behavior of actual tool execution
- use list hooks to control what the LLM sees
