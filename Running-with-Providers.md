# Running with Providers

This page shows the full “advertise tools, let the LLM choose one, then run it” flow for each provider.

## Shared Setup

```python
from typing import Annotated

from pydantic import Field

from ai_agents.tool import tool


@tool()
def say_hello(name: Annotated[str, Field(description="Name of the person to greet")]) -> str:
    """
    Use this function to say hello to someone
    """
    return f"Hello, {name}!"
```

## OpenAI

```python
from openai import OpenAI

from ai_agents.tool_collection_openai import ToolCollectionOpenAI


collection = ToolCollectionOpenAI(say_hello)
client = OpenAI()

message = client.chat.completions.create(
    model="gpt-4o",
    tools=collection.tools(strict=True),
    max_tokens=100,
    messages=[
        {"role": "user", "content": "Say hello to Alice"}
    ],
)

result = collection.invoke_fn(message.choices[0].message.tool_calls[0])

payload = result["say_hello"]
print(payload.result)
print(payload.extras["tool_call_id"])
```

Use `payload.result` for the actual tool output. The OpenAI adapter also preserves `tool_call_id` in `payload.extras`.

## Anthropic

```python
import anthropic
from anthropic.types import ToolUseBlock

from ai_agents.tool_collection_anthropic import ToolCollectionAnthropic


collection = ToolCollectionAnthropic(say_hello)
client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-3-haiku-20240307",
    tools=collection.tools(),
    max_tokens=100,
    messages=[
        {"role": "user", "content": "Say hello to Alice"}
    ],
)

tool_use = next(filter(lambda block: isinstance(block, ToolUseBlock), message.content))
result = collection.invoke_fn(tool_use)

payload = result["say_hello"]
print(payload.result)
print(payload.extras["tool_call_id"])
```

## Gemini

```python
from google import genai
from google.genai import types

from ai_agents.tool_collection_gemini import ToolCollectionGemini


collection = ToolCollectionGemini(say_hello)
client = genai.Client()

config = types.GenerateContentConfig(
    tools=collection.tools(),
)

response = client.models.generate_content(
    model="gemini-2.0-flash",
    contents="Say hello to Alice",
    config=config,
)

result = collection.invoke_fn(response.function_calls[0])

payload = result["say_hello"]
print(payload.result)
print(payload.extras)
```

Gemini does not populate a provider-specific `tool_call_id` in the same way, so `extras` is commonly `None`.

## Multiple Tool Calls

You can execute multiple tool calls through one collection invocation:

```python
results = collection.invoke_fn(
    function_call_1,
    function_call_2,
)

first = results["tool_name_1"].result
second = results["tool_name_2"].result
```

## Async Invocation

The library supports both sync and async tools transparently through:

- `invoke_fn(...)`
- `invoke_fn_async(...)`

Example:

```python
results = await collection.invoke_fn_async(function_call)
```

The collection resolves:

- synchronous tools directly
- asynchronous tools by awaiting them internally

## Serving an LLM Integration

In a typical application server, the control flow looks like this:

1. Build the provider-specific collection during app startup.
2. Pass `collection.tools()` into the provider request.
3. Detect tool call objects in the provider response.
4. Execute them with `collection.invoke_fn(...)`.
5. Feed the tool result back into your provider conversation loop.

That keeps:

- tool schema generation centralized
- validation inside the library
- provider-specific payload parsing inside the collection
- your application focused on orchestration rather than per-provider tool plumbing
