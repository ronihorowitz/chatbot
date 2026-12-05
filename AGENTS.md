# Course guidelines

This repository contains basic LangGraph chatbots for an agents course. The goal is to teach students the basic mechanisms of LangGraph chatbots, both with and without a checkpointer.

- Keep examples simple, clear, and focused on the mechanisms being taught.
- Always generate chatbot code as Google Colab-compatible Jupyter notebooks (`.ipynb`). Include any setup and dependency installation needed to run the notebooks in Colab.
- Cover chatbot state and conversation history both without a checkpointer and with a checkpointer, making the differences clear to students.
- In every notebook, draw the graph right after building it, as a Mermaid diagram: `display(Image(graph.get_graph().draw_mermaid_png()))`, with a short markdown cell before it. It is rendered by mermaid.ink, so it needs internet access.
- Launch Gradio with `demo.launch(share=False)`. In Colab, Gradio's default public share link (gradio.live) can make the launch cell hang forever without showing the app; `share=False` shows it through Colab's own connection.
- Always commit completed code changes and push them to the remote GitHub repository.
