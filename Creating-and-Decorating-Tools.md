# Creating and Decorating Tools

Use `@tool(...)` to register a callable as a tool.

## Basic Function Tool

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

The decorator stores:

- a tool name: `say_hello`
- a tool description: the docstring
- an input schema: from type hints plus `Field(...)`
- sync/async behavior: from the callable itself

## Providing Name and Description Explicitly

Use decorator arguments to set name or description:

```python
@tool(
    name="convert_temperature",
    description="Convert temperatures between Celsius and Fahrenheit",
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

## Documenting Parameters

Parameter descriptions are taken from `Annotated[..., Field(...)]` metadata.

```python
@tool()
def format_currency(
    amount: Annotated[float, Field(description="Amount to format")],
    currency: Annotated[str, Field(description="Three-letter currency code")],
) -> str:
    """
    Format an amount with a currency code
    """
    return f"{currency} {amount:.2f}"
```

If you skip `Field(...)`, typing still works; you just lose parameter descriptions in the generated schema.

## Async Tools

Async tools are supported directly:

```python
import asyncio


@tool()
async def say_hello_async(
    name: Annotated[str, Field(description="Name of the person to greet")]
) -> str:
    """
    Use this function to say hello to someone asynchronously
    """
    await asyncio.sleep(0.1)
    return f"Hello, {name}!"
```

The decorator records async/sync behavior so collection invocation uses the correct path.

## Class-Based Tools

Any callable object can be decorated as a tool:

```python
@tool(description="A greeting tool")
class SayHello:
    def __call__(self, name: str) -> str:
        return f"Hello, {name}!"
```

For callable objects, the library inspects `__call__` to build metadata, and the object itself is invoked.

## Tool Metadata

Stored metadata includes:

- `name`
- `description`
- `model` (the generated Pydantic input model)
- `is_async`

You can retrieve it with:

```python
from ai_agents.tool import tool_metadata

metadata = tool_metadata(say_hello)
print(metadata.name)
print(metadata.description)
print(metadata.is_async)
```

## Calling Tools with Validated Parameters

Use `call_with_params(...)` to validate and call with a raw payload.

```python
from ai_agents.tool import call_with_params

result = call_with_params(say_hello, {"name": "Alice"})
```

It accepts either:

- a JSON string
- a Python `dict`

and validates that payload against the generated input model before calling the tool.

## Input Schema Generation

Use `input_schema(...)` to inspect the shared schema:

```python
from ai_agents.tool import input_schema

schema = input_schema(say_hello)
```

Provider adapters use this shared schema and transform it into the provider-specific tool-list format.
