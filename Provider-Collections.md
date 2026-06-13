# Provider Collections

A provider collection turns decorated tools into the format expected by an LLM SDK.

Use one of the built-in collections:

- `ToolCollectionOpenAI`
- `ToolCollectionAnthropic`
- `ToolCollectionGemini`

## OpenAI

```python
from ai_agents.tool_collection_openai import ToolCollectionOpenAI

collection = ToolCollectionOpenAI(say_hello, say_goodbye)
tools = collection.tools(strict=True)
```

Pass `tools` to the OpenAI request.

```python
message = client.chat.completions.create(
    model="gpt-4o",
    tools=tools,
    messages=[{"role": "user", "content": "Say hello to Alice"}],
)
```

Use `strict=True` when you want OpenAI strict tool schemas.

## Anthropic

```python
from ai_agents.tool_collection_anthropic import ToolCollectionAnthropic

collection = ToolCollectionAnthropic(say_hello)
tools = collection.tools()
```

Pass `tools` to `client.messages.create(...)`.

## Gemini

```python
from ai_agents.tool_collection_gemini import ToolCollectionGemini

collection = ToolCollectionGemini(say_hello)
tools = collection.tools()
```

Pass `tools` through `GenerateContentConfig`.

```python
from google.genai import types

config = types.GenerateContentConfig(tools=tools)
```

## Executing Tool Calls

After the provider returns a tool call, pass it back to the same collection.

```python
result = collection.invoke_fn(tool_call)
payload = result["say_hello"]

print(payload.result)
print(payload.extras)
```

`payload.result` is the value returned by your Python tool.

`payload.extras` contains provider-specific data when available, such as an OpenAI or Anthropic tool call id.

## Visible Tool Metadata

Use `collection.visible_tools()` when you need the hook-filtered tool list without provider-specific schema objects.

```python
for metadata in collection.visible_tools():
    print(metadata.name, metadata.description)
```

## Async Execution

Use `invoke_fn_async(...)` in async application code.

```python
result = await collection.invoke_fn_async(tool_call)
```

This works with both sync and async tools.

## Custom Provider Collections

Most applications should use the built-in provider collections.

Create a custom collection only when you are adding support for another provider SDK. A custom collection needs to:

- build that provider's tool declaration format in `tools(...)`
- convert that provider's tool-call object into a tool name and argument payload
- return execution results in the same `FunctionOutputPayload` shape used by the built-in collections

Use the built-in provider collection classes as examples when writing a new adapter.
