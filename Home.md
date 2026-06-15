# ai_agents Wiki

`ai_agents` lets you expose typed Python functions as LLM tools for OpenAI, Anthropic, and Google Gemini.

Use it when you want to:

- write a tool once and use it with more than one provider
- generate tool schemas from Python type hints
- validate model-supplied arguments before your function runs
- keep provider payload handling out of your tool functions
- add hooks for argument cleanup, result shaping, or tool disclosure
- inspect the currently visible tool set after disclosure hooks run
- tag tools so hooks and application code can group or filter them

## Quick Start

```python
from typing import Annotated

from pydantic import Field

from ai_agents.tool import tool
from ai_agents.tool_collection_openai import ToolCollectionOpenAI


@tool()
def say_hello(name: Annotated[str, Field(description="Name of the person to greet")]) -> str:
    """
    Say hello to someone.
    """
    return f"Hello, {name}!"


collection = ToolCollectionOpenAI(say_hello)
tools = collection.tools()
```

Pass `tools` to the provider SDK. When the model returns a tool call, run it with:

```python
result = collection.invoke_fn(tool_call)
print(result["say_hello"].result)
```

## Main Pages

- [Creating and Decorating Tools](Creating-and-Decorating-Tools): define functions the model can call
- [Running with Providers](Running-with-Providers): pass tools to OpenAI, Anthropic, or Gemini and execute tool calls
- [Hooks](Hooks): modify arguments, results, or the list of tools shown to the model
- [Provider Collections](Provider-Collections): choose the right collection class and understand provider differences
