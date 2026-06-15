# Creating and Decorating Tools

A tool is a typed Python callable decorated with `@tool()`.

Use normal Python annotations for validation. Use `Annotated[..., Field(...)]` when you want useful parameter descriptions in the schema shown to the model.

## Basic Function Tool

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

By default:

- the function name becomes the tool name
- the docstring becomes the tool description
- parameter annotations become the input schema
- sync and async functions are both supported

## Set the Tool Name or Description

Pass `name` or `description` when the Python function name is not what you want the model to see.

```python
@tool(
    name="convert_temperature",
    description="Convert temperatures between Celsius and Fahrenheit.",
)
def temp_convert(
    value: Annotated[float, Field(description="Temperature value to convert")],
    from_unit: Annotated[str, Field(description="Current unit: C or F")],
    to_unit: Annotated[str, Field(description="Target unit: C or F")],
) -> float:
    if from_unit == to_unit:
        return value
    if from_unit == "C" and to_unit == "F":
        return (value * 9 / 5) + 32
    if from_unit == "F" and to_unit == "C":
        return (value - 32) * 5 / 9
    raise ValueError("Unsupported conversion")
```

## Add Tags

Use `tags` to group tools for filtering, policy checks, telemetry, or UI display.

```python
@tool(description="Search public docs.", tags={"search", "public"})
def search_docs(query: str) -> list[str]:
    return run_search(query)
```

Tags are available from `tool_metadata(...)`, `collection.visible_tools()`, and hook metadata.

## Describe Parameters

Parameter descriptions help the model call the tool correctly.

```python
@tool()
def format_currency(
    amount: Annotated[float, Field(description="Amount to format")],
    currency: Annotated[str, Field(description="Three-letter currency code")],
) -> str:
    """
    Format an amount with a currency code.
    """
    return f"{currency} {amount:.2f}"
```

Plain annotations still work:

```python
@tool()
def double(value: int) -> int:
    """
    Double an integer.
    """
    return value * 2
```

Use `Field(description=...)` for arguments where the model needs extra context.

## Async Tools

Decorate async functions the same way.

```python
import asyncio


@tool()
async def say_hello_async(
    name: Annotated[str, Field(description="Name of the person to greet")]
) -> str:
    """
    Say hello to someone asynchronously.
    """
    await asyncio.sleep(0.1)
    return f"Hello, {name}!"
```

Use `collection.invoke_fn_async(...)` when your application flow is async.

## Callable Objects

Callable objects can be tools too.

```python
@tool(description="Say hello to someone.")
class SayHello:
    def __call__(self, name: str) -> str:
        return f"Hello, {name}!"
```

Use this when the tool needs constructor configuration or shared state.

## Calling a Tool Directly

Use `call_with_params(...)` when you want to validate a raw payload and call a tool outside a provider flow.

```python
from ai_agents.tool import call_with_params

result = call_with_params(say_hello, {"name": "Alice"})
```

The payload can be a Python `dict` or a JSON string.

## Inspecting Tool Information

Use these helpers when you need to inspect a decorated tool:

```python
from ai_agents.tool import input_schema, tool_metadata

metadata = tool_metadata(say_hello)
schema = input_schema(say_hello)

print(metadata.name)
print(metadata.description)
print(schema)
```
