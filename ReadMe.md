# Watson AI Chatbot

An intelligent chatbot powered by IBM Watson AI using the Granite 3-8B model and built with Streamlit.

## Features

- IBM Watson Granite 3-8B language model integration
- Slate 125M embedding model for document retrieval
- Real-time chat interface with Streamlit
- Document processing and semantic search

## Setup Instructions

### Prerequisites

- Python 3.8+
- IBM Watson Machine Learning API access
- IBM Cloud project credentials

### Installation

1. Clone the repository:

```bash
git clone https://github.com/mishraSakhi/watsonbot.git
cd watsonbot


[1] You type a question in the chat
↓
[2] Bot sends your question to backend
↓
[3] Backend uses embeddings to understand your question
↓
[4] Similar chunks are searched from saved GitHub docs (via FAISS)
↓
[5] Relevant chunks + your question are sent to the Watsonx LLM
↓
[6] LLM generates the final answer
↓
[7] Chatbot shows the answer + source files

```
