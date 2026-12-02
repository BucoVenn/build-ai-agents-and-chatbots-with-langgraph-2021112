# TechNest Customer Service Chatbot (Agentic AI + LangGraph)

A customer service / sales chatbot for a laptop store. A Router agent sends each message to one of 3 specialist agents:

- **Order Status Agent**: looks up orders from `data/Laptop Orders.csv`
- **Refund Policy Agent**: answers return/refund questions and checks the 30-day window
- **Product Suggestion Agent**: recommends laptops by budget from `data/Laptop pricing.csv`

Conversation memory uses LangGraph `MemorySaver` (tested over 7 turns on one `thread_id`).
LLM: Google Gemini Flash via the free tier of the Google AI API ($0 to run).

## Run it
1. Get a free key at https://aistudio.google.com/apikey
2. Add it as a Codespaces secret named `GOOGLE_API_KEY` (or copy `.env.example` to `.env`)
3. `pip install -r requirements.txt`
4. Open `customer_service_chatbot.ipynb` → Run All

Built on the starter code: https://github.com/myrah/build-ai-agents-and-chatbots-with-langgraph-2021112 (switched from Azure OpenAI to the Google AI API)
