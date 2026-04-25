# AI Agent with Gradio Chat Interface

An AI-powered conversational agent built with LangChain and Google Gemini, featuring tool-calling capabilities and a web-based chat UI powered by Gradio.

## Features

- **Conversational AI Agent** — Uses Google's Gemini 2.5 Flash model via LangChain to answer user questions.
- **Tool Calling** — The agent can invoke custom tools to retrieve real-time information. Currently includes a `get_date` tool that returns today's date.
- **Gradio Web UI** — A clean, browser-based chat interface for interacting with the agent.
- **Ollama Support** — Optional local model support via Ollama (e.g., `qwen2.5:1.5b`) for offline use.

## Project Structure

```
s25_BuildAIAgent/
├── main.py              # Application entry point (agent + Gradio UI)
├── .env                 # Environment variables (API keys)
├── requirements.txt     # Python dependencies
└── README.md            # This file
```

## Prerequisites

- Python 3.10+
- A [Google AI API key](https://aistudio.google.com/apikey) for Gemini
- (Optional) [Ollama](https://ollama.com/) installed locally for local model support

## Setup

### 1. Clone the project

```bash
cd s25_BuildAIAgent
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root with your API key:

```
GOOGLE_API_KEY=your_google_api_key_here
```

## Usage

### Run the application

```bash
python main.py
```

This launches a Gradio web interface. Open the URL shown in the terminal (typically `http://127.0.0.1:7860`) in your browser to start chatting with the agent.

### Example questions

- "What is today's date?"
- "Tell me a joke."
- "Explain quantum computing in simple terms."

### Using a local model (optional)

To use a local Ollama model instead of Gemini, edit `main.py`:

1. Comment out the Gemini line:
   ```python
   # llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash", ...)
   ```
2. Uncomment the Ollama line:
   ```python
   llm = ChatOllama(model="qwen2.5:1.5b")
   ```
3. Make sure Ollama is running and the model is pulled:
   ```bash
   ollama pull qwen2.5:1.5b
   ```

> **Note:** Small local models may not reliably support tool calling. For best results, use Gemini or a larger Ollama model (7B+).

## Custom Tools

You can add your own tools for the agent to use. Define a function with the `@tool` decorator:

```python
@tool
def get_weather(city: str) -> str:
    """Returns the current weather for a given city."""
    # Your implementation here
    return f"The weather in {city} is sunny."
```

Then add it to the agent's tool list:

```python
agent = create_agent(llm, tools=[get_date, get_weather])
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `langchain` | Agent framework and orchestration |
| `langchain-google-genai` | Google Gemini LLM integration |
| `langchain-ollama` | Ollama local model integration |
| `langgraph` | Agent execution graph |
| `gradio` | Web-based chat UI |
| `python-dotenv` | Load environment variables from `.env` |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ImportError: cannot import name 'ChatGoogleGenerativeAI'` | Run `pip install langchain-google-genai` |
| `model does not support tools` | Switch to a model that supports tool calling (Gemini or Ollama 7B+) |
| `404 NOT_FOUND` for a model | The model name may be outdated; check [Google AI docs](https://ai.google.dev/models) for current model names |
| Gradio UI not loading | Make sure port 7860 is not in use; check terminal output for the correct URL |
