# Calculator MCP Server
[![Trust Score](https://archestra.ai/mcp-catalog/api/badge/quality/githejie/mcp-server-calculator)](https://archestra.ai/mcp-catalog/githejie__mcp-server-calculator)

A Model Context Protocol server for calculating. This server enables LLMs to use calculator for precise numerical calculations.

### Available Tools

- `calculate` - Calculates/evaluates the given expression.
  - `expression` (string, required): Expression to be calculated

### Expression syntax

Expressions support arithmetic operators `+`, `-`, `*`, `/`, `//` (floor division),
`%` (modulus), `**` (power), unary `-`, and parentheses. `^`, `×`, and `÷` are also
accepted as aliases for `**`, `*`, and `/`, respectively.

Python `math` functions and constants are available by their bare names. For example:

```text
sin(pi/2)
sqrt(16) + pow(2, 5)
cos(0)
log(e)
```

Names outside the Python `math` module are not supported. For example, `min(...)`,
`Rational(...)`, and other Python built-ins or SymPy names are not available. Use
arithmetic expressions instead, such as `7/3 - 1/3`.

## Installation

### Using uv (recommended)

When using [`uv`](https://docs.astral.sh/uv/) no specific installation is needed. We will
use [`uvx`](https://docs.astral.sh/uv/guides/tools/) to directly run *mcp-server-calculator*.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Using PIP

Alternatively you can install `mcp-server-calculator` via pip:

```bash
pip install mcp-server-calculator
```

After installation, you can run it as a script using:

```bash
python -m mcp_server_calculator
```

## Configuration

### Using uv (recommended)

Add this to your MCP client settings:

```json
"mcpServers": {
  "calculator": {
    "command": "uvx",
    "args": ["mcp-server-calculator"]
  }
}
```

### Using PIP

Alternatively add this to your MCP client settings:

```json
"mcpServers": {
  "calculator": {
    "command": "python",
    "args": ["-m", "mcp_server_calculator"]
  }
}
```

## License

mcp-server-calculator is licensed under the MIT License. This means you are free to use, modify, and distribute the software, subject to the terms and conditions of the MIT License. For more details, please see the LICENSE file in the project repository.
