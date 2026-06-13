# ai_agents Wiki

`ai_agents` is a small Python framework for exposing typed Python callables as LLM tools across OpenAI, Anthropic, and Google Gemini.

This wiki is organized around the main extension points in the library:

- [Creating and Decorating Tools](Creating-and-Decorating-Tools)
- [Provider Collections](Provider-Collections)
- [Hooks](Hooks)
- [Running with Providers](Running-with-Providers)

## Core Model

At a high level, the library has four moving parts:

1. Decorate a function or callable object with `@tool(...)`.
2. Put one or more tools into a provider-specific `ToolCollection`.
3. Pass `collection.tools()` to the provider SDK.
4. When the model returns a tool invocation, execute it through `collection.invoke_fn(...)`.

## Minimal Example

```python
from typing import Annotated

from pydantic import Field

from ai_agents.tool import tool
from ai_agents.tool_collection_openai import ToolCollectionOpenAI


@tool()
def say_hello(name: Annotated[str, Field(description="Name of the person to greet")]) -> str:
    """
    Use this function to say hello to someone
    """
    return f"Hello, {name}!"


collection = ToolCollectionOpenAI(say_hello)
tools = collection.tools()
```

The `@tool()` decorator captures:

- the tool name
- the tool description
- the input schema derived from annotations
- whether the callable is synchronous or asynchronous

The collection then adapts that shared tool definition to a provider-specific schema.

## What to Read Next

- If you are defining tools, start with [Creating and Decorating Tools](Creating-and-Decorating-Tools).
- If you are adapting or extending a provider integration, read [Provider Collections](Provider-Collections).
- If you want to intercept arguments, responses, or tool disclosure, read [Hooks](Hooks).
- If you want a concrete request/response flow with each SDK, read [Running with Providers](Running-with-Providers).
