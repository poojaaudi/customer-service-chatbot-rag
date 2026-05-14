# RAG Fashion Customer Service Chatbot

A demonstration project that builds an e-commerce customer support chatbot with LangChain and large language models.

This notebook-based demo shows:
- a vanilla chatbot powered by an LLM
- a retrieval-augmented generation (RAG) chatbot using a synthetic customer service FAQ dataset
- text chunking, vector embeddings, and augmented prompting for accurate support answers

## Repository name
`rag-fashion-customer-service-chatbot`

## Description
A LangChain notebook demo for a fashion e-commerce customer support chatbot using vanilla and retrieval-augmented responses.

## Features
- Basic customer service chatbot flow
- Knowledge-base augmentation with vector search
- Example queries for returns, refunds, and support policies
- Uses NVIDIA/OpenAI embeddings and ChatOpenAI

## Setup
1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install dependencies in the notebook or with:
   ```bash
   pip install python-dotenv openai==1.59.4 langchain==0.3.14 langchain_community==0.3.14 langchain_openai==0.2.14 faiss-cpu
   ```
4. Add a `.env` file with your OpenAI API key:
   ```bash
   OPENAI_API_KEY=your_api_key_here
   ```

## Usage
1. Open `Customer_Service_Chatbot.ipynb` in Jupyter or VS Code.
2. Run the cells in order to:
   - initialize a chat model
   - build a vector knowledge base from synthetic FAQ text
   - compare vanilla vs. RAG chatbot responses
3. Modify the sample queries and dataset text to adapt the demo to your own e-commerce domain.

## Notes
- The notebook currently uses a synthetic dataset for demo purposes.
- For production use, replace the sample text with real customer service policy documents and secure your API keys.
