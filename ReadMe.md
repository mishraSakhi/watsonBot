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

| Stage | File         | Function                   | Purpose                                  |
| ----- | ------------ | -------------------------- | ---------------------------------------- |
| 1     | `chatbot.py` | `st.chat_input`            | Accepts user prompt                      |
| 2     | `chatbot.py` | `display_chat_interface()` | Displays chat UI and calls backend       |
| 3     | `chatbot.py` | `retrieve_results()`       | Initiates backend processing             |
| 4     | `utils.py`   | `invoke(chain)`            | LangChain pipeline to process input      |
| 5     | `utils.py`   | Inside the chain           | Condense → Embed → Search → Prompt → LLM |
| 6     | `chatbot.py` | `display_chat_interface()` | Shows answer, docs, saves chat state     |
