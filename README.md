# Digi_RAG_Waiter

Restaurant Assistant using Agentic RAG
Overview

In this project, I built a conversational restaurant assistant that behaves like a waiter and interacts with users in a natural way. The goal was to create a system that can understand user questions, check if they are relevant to a restaurant, and respond appropriately using information from a menu dataset.

This project is based on the idea of Retrieval-Augmented Generation (RAG), combined with an agent-based workflow, where different steps like understanding the question, retrieving data, and generating responses are handled in a structured pipeline.

What this project does
Greets the user and starts a conversation
Understands what the user is asking
Checks whether the question is related to a restaurant or not
Retrieves relevant menu information using semantic search
Generates a response using an LLM
Improves the response to make it sound more natural
Handles multiple turns of conversation

How it works

The system is divided into multiple steps:

First, it greets the user.
Then it evaluates the user’s question to see if it makes sense in a restaurant setting.
If the question is relevant, it searches for similar information in the menu dataset.
The retrieved data is passed to the language model to generate an answer.
The answer is refined to make it more polite and human-like.
If the question is not relevant, it responds accordingly instead of giving a wrong answer.

This flow is implemented using an agent-based design, where each step has a specific role.

Technologies used
Python
LangChain
LangGraph
OpenAI (gpt-4o-mini)
FAISS (for vector search)
Unstructured (for reading Excel data)

Dataset

The project uses an Excel file containing restaurant menu data. This data is processed and converted into embeddings so that the system can perform semantic search and retrieve relevant results based on user queries.

How to run

Install the required libraries:
pip install langchain-community langchain-openai unstructured faiss-cpu langgraph openpyxl
Add your OpenAI API key in the code.
Open the notebook and run all cells.
Start interacting with the assistant through the input prompt.

Example

User: What do you have in your menu?
Assistant: We offer a variety of dishes including dumplings, buns, and rice-based items. Let me know if you’d like recommendations.

User: What is the weather today?
Assistant: I’m here to help with restaurant-related queries. Let me know if you’d like to see the menu.

What I learned

While working on this project, I got a better understanding of:

How RAG systems work in practice
How to design agent-based workflows
Using vector databases like FAISS for retrieval
Improving LLM responses with structured pipelines
Handling user intent and filtering irrelevant queries

Final note

This project helped me understand how to combine retrieval systems with LLMs to build something practical and interactive. It’s a simple but solid step towards building more advanced conversational AI systems.
