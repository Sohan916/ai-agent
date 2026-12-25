# Loopsmith

**A tiny AI coding agent for your terminal, built from scratch in Python.**

## Description

Give Loopsmith a request in plain English and it works through your code until it has an answer. It can:

- **List** files and directories
- **Read** source code
- **Write** new files or overwrite existing ones
- **Run** Python scripts and read their output

It uses the OpenAI SDK pointed at [OpenRouter](https://openrouter.ai) and works on the bundled `calculator/` project, a simple expression evaluator.

> [!WARNING]
> This is a learning project, not a hardened tool. It can overwrite files and execute Python code on your machine. Read [Safety](#safety) before running it.

## Motivation

AI coding agents can feel like magic, but the core idea is simple: **call a model, run the tools it asks for, send back the results, repeat.**

Loopsmith shows that loop with *no agent framework* in the way. The code is short enough to read in one sitting, and the small sample project gives the agent something real to explore, fix and extend.

## Quick Start

You need [uv](https://docs.astral.sh/uv/), Python 3.13+ and an [OpenRouter API key](https://openrouter.ai/keys).

1. **Clone the repo and install dependencies**

   ```bash
   git clone https://github.com/Sohan916/ai-agent.git
   cd ai-agent
   uv sync
   ```

2. **Add your API key**

   ```bash
   echo 'OPENROUTER_API_KEY=your-key-here' > .env
   ```

3. **Ask it something**

   ```bash
   uv run main.py "How does the calculator handle operator precedence?"
   ```

Run it from the repository root, because the `./calculator` path is resolved from the current directory.

## Usage

```bash
uv run main.py "<prompt>" [--verbose]
```

`--verbose` also prints tool arguments, tool results and the token usage of the final response.

### Example prompts

```bash
uv run main.py "Run the calculator's tests and summarise the results"
uv run main.py "Add support for a ** exponent operator to the calculator" --verbose
```

Prompts that change code edit `calculator/` *in place*. Use `git diff` to review the changes and `git restore calculator` to undo edits to tracked files.

### How it works

1. `main.py` sends the system prompt, your request and the tool schemas to the model.
2. If the model asks for tools, `call_function.py` runs them and appends the results to the conversation.
3. The loop repeats until the model replies without a tool call. That reply is printed as the answer.

If there is no answer after **20 iterations**, the agent exits with status 1.

### Tools

| Tool | What it does |
| --- | --- |
| `get_files_info` | Lists a directory with file sizes |
| `get_file_content` | Reads a file, up to 10,000 characters |
| `write_file` | Creates or overwrites a file, including parent directories |
| `run_python_file` | Runs a `.py` file with optional arguments and a 30-second timeout |

### Configuration

| Setting | Where | Default |
| --- | --- | --- |
| API key | `OPENROUTER_API_KEY` in `.env` | None, required |
| Model | `model` in `main.py` | `openrouter/free` |
| Iteration limit | `range(20)` in `main.py` | 20 |
| Working directory | `call_function.py` | `./calculator` |
| File read limit | `MAX_CHARS` in `config.py` | 10,000 characters |

If you change the model, choose one that supports tool calling.

### Safety

Each tool rejects paths outside the working directory, such as `../main.py` or `/bin/cat`. **That check is not a sandbox:**

- **Executed code is unrestricted.** The agent can write a Python file and then run it with your user's permissions, including network access and access to files elsewhere.
- **Symlinks are not resolved.** A link inside `calculator/` can point outside it.
- **Nothing asks for confirmation** before a write or a run.

File contents and script output are also sent to OpenRouter and the model provider, so keep secrets out of the working directory. For stronger isolation, run the agent in a container or VM.

## Contributing

Issues and pull requests are welcome. To propose a change:

1. Fork the repo and create a branch.
2. Make your change and run the checks below.
3. Open a pull request that explains what changed and why.

### Project layout

```text
main.py            CLI and agent loop
call_function.py   Tool registry and dispatcher
prompts.py         System prompt
config.py          File read limit
functions/         Tool implementations and their schemas
calculator/        Sample project the agent works on
test_*.py          Manual check scripts for each tool
```

### Running the tests

Run the calculator's unit tests:

```bash
uv run calculator/tests.py
```

The `test_*.py` files in the root print tool output for you to inspect. They contain no assertions, so run them directly rather than with pytest:

```bash
uv run test_get_files_info.py
uv run test_get_file_content.py
uv run test_run_python_file.py
uv run test_write_file.py
```

**Note:** `test_write_file.py` overwrites `calculator/lorem.txt` and creates `calculator/pkg/morelorem.txt`.

### Adding a tool

1. Create a module in `functions/` with a function that takes `working_directory` first and returns a non-empty string, plus its schema.
2. Add the schema to `available_functions` and the function to `function_map` in `call_function.py`.
3. Mention the new capability in `prompts.py`.

Leave `working_directory` out of the schema. The dispatcher supplies it, so the model can't choose it.
