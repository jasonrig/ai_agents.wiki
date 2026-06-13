# Provider Collections

`ToolCollection` is the shared base class. Provider collections adapt the shared registry to each provider schema.

Available provider adapters in this repository:

- `ToolCollectionOpenAI`
- `ToolCollectionAnthropic`
- `ToolCollectionGemini`

## Shared Responsibilities

Each provider collection does two things:

1. `tools(...)`
   Build and return the provider-specific tool-list payload.

2. `extract_parameters(...)`
   Convert a provider tool-call object into a shared `FunctionInputPayload`.

## OpenAI Collection

```python
from ai_agents.tool_collection_openai import ToolCollectionOpenAI

collection = ToolCollectionOpenAI(say_hello, say_goodbye)
tools = collection.tools(strict=True)
```

OpenAI tool declarations are emitted as:

```python
{
    "type": "function",
    "function": {
        "name": "...",
        "description": "...",
        "strict": True,
        "parameters": {...},
    },
}
```

`strict=True` adds `additionalProperties=False` recursively for object schemas.

## Anthropic Collection

```python
from ai_agents.tool_collection_anthropic import ToolCollectionAnthropic

collection = ToolCollectionAnthropic(say_hello)
tools = collection.tools()
```

Anthropic expects:

```python
{
    "name": "...",
    "description": "...",
    "input_schema": {...},
}
```

## Gemini Collection

```python
from ai_agents.tool_collection_gemini import ToolCollectionGemini

collection = ToolCollectionGemini(say_hello)
tools = collection.tools()
```

Gemini uses `Tool` objects containing `FunctionDeclaration` instances.

## Building a New Provider Collection

Add another provider with this pattern:

```python
from typing import Any, List

from ai_agents.tool import ToolCollection, FunctionInputPayload, input_schema


class ToolCollectionExample(ToolCollection[Any, Any, str]):
    def tools(self) -> List[Any]:
        output = []
        for metadata, callable_tool in self._tools_for_llm():
            schema = input_schema(callable_tool)
            output.append({
                "name": metadata.name,
                "description": metadata.description,
                "schema": schema,
            })
        return output

    def extract_parameters(self, inp: Any) -> FunctionInputPayload:
        return FunctionInputPayload(
            name=inp.name,
            arguments=inp.arguments,
            extras=None,
        )
```

Key points:

- use `self._tools_for_llm()` inside `tools()`
- use `input_schema(...)` as the provider-agnostic schema source
- convert incoming provider payloads into `FunctionInputPayload`

## Invocation Results

`invoke_fn(...)` and `invoke_fn_async(...)` always return:

```python
dict[str, FunctionOutputPayload]
```

Each `FunctionOutputPayload` contains:

- `result`: the actual tool return value
- `extras`: provider-specific metadata such as `tool_call_id`

This keeps provider metadata while leaving tool code unchanged.
