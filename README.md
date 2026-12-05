# LangGraph chatbots

Three short Google Colab notebooks for an agents course. They build the same geography
chatbot step by step, to show how a LangGraph chatbot keeps track of a conversation.
The bot answers only geography questions and politely refuses anything else.

| Notebook | What it shows | |
|---|---|---|
| 1. Keeping history ourselves | A one-node graph with **no checkpointer**. The conversation is kept in a Python list outside the graph and sent in full on every turn. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/chatbot/blob/main/1-chatbot-history.ipynb) |
| 2. Memory with a checkpointer | The same graph compiled with `InMemorySaver`. Each turn sends only the new message; the checkpointer restores the conversation for its `thread_id`. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/chatbot/blob/main/2-chatbot-checkpointer.ipynb) |
| 3. A Gradio web interface | Notebook 2 with a `gr.ChatInterface` instead of the input loop. Each browser session gets its own `thread_id`. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/chatbot/blob/main/3-gradio-interface.ipynb) |

Each notebook also draws its graph right after building it, as a Mermaid diagram:
`display(Image(graph.get_graph().draw_mermaid_png()))` turns the graph into Mermaid (a text
format for diagrams) and shows it as a picture, here `START → chatbot → END`. To see the
Mermaid text itself, run `print(graph.get_graph().draw_mermaid())`. The picture is rendered by
the online service mermaid.ink, so that cell needs internet access (Colab has it).

## Running them

1. Open a notebook with its badge.
2. Add your OpenAI key to Colab secrets (the key icon in the left sidebar) under the name
   `OPENAI_API_KEY`, and enable notebook access.
3. Run the cells in order.

Each notebook installs what it needs (`langgraph`, `langchain`, `langchain-openai`, and
`gradio` in notebook 3).

Notebook 3 launches Gradio with `demo.launch(share=False)`. In Colab, Gradio's default
public share link (gradio.live) can make the launch cell run forever without showing the app;
`share=False` shows it inside the notebook through Colab's own connection, with a
"Running on" link above it that opens the app in a new tab (for you only).

## Files

- `1-chatbot-history.ipynb`, `2-chatbot-checkpointer.ipynb`, `3-gradio-interface.ipynb`: the notebooks.
- `prompts/`: the prompt that builds each notebook.
- `AGENTS.md`: guidelines for coding agents working on this repository (`CLAUDE.md` points to it).

## Next

[mcp-example](https://github.com/ronihorowitz/mcp-example) adds tools to the Gradio chatbot,
taken from an external MCP server (Tavily web search).
