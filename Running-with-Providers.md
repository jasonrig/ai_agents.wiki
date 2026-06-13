# Running with Providers

The flow is the same for each provider:

1. Create decorated tools.
2. Put them in a provider collection.
3. Pass `collection.tools()` to the provider request.
4. Run returned tool calls with `collection.invoke_fn(...)`.
5. Send the tool result back through your normal provider conversation flow.

## Shared Tool

```python
from typing import Annotated

from pydantic import Field

from ai_agents.tool import tool


@tool()
def say_hello(name: Annotated[str, Field(description="Name of the person to greet")]) -> str:
    """
    Say hello to someone.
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

tool_call = message.choices[0].message.tool_calls[0]
result = collection.invoke_fn(tool_call)

payload = result["say_hello"]
print(payload.result)
print(payload.extras["tool_call_id"])
```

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

tool_use = next(block for block in message.content if isinstance(block, ToolUseBlock))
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

tool_call = response.function_calls[0]
result = collection.invoke_fn(tool_call)

payload = result["say_hello"]
print(payload.result)
print(payload.extras)
```

Gemini commonly returns `None` for `payload.extras`.

## Multiple Tool Calls

Pass multiple calls to `invoke_fn(...)`.

```python
results = collection.invoke_fn(
    function_call_1,
    function_call_2,
)

first = results["tool_name_1"].result
second = results["tool_name_2"].result
```

## Async Invocation

Use `invoke_fn_async(...)` in async code.

```python
results = await collection.invoke_fn_async(function_call)
```

The same collection can execute sync and async tools.
