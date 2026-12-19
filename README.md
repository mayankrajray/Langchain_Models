# LangChain Models — Learning Journey

My notes and code while learning the **Models** component of [LangChain](https://python.langchain.com/).

## Structure

| Folder | Topic |
|---|---|
| `1.LLMs/` | Text-in / text-out language models |
| `2.ChatModels/` | Chat models (OpenAI, Anthropic, Gemini, Hugging Face) |
| `3.EmbeddingModels/` | Embedding models and similarity search |

## Setup

```bash
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

Create a `.env` file in the project root with your API keys (it is git-ignored):

```
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GOOGLE_API_KEY=...
HUGGINGFACEHUB_API_TOKEN=...
```

Verify the install:

```bash
python test.py
```
