# Overview
Darb AI Assistant – AE-203

1. Project Overview

Darb AI Assistant is a bilingual (Arabic and English) AI-powered customer service assistant for public transportation. It helps users with fares, discounts, delays, cancellations, trip status, tickets, and refund policies.

The assistant uses Retrieval-Augmented Generation (RAG) to provide answers based on official Darb policies.

2. Project Workflow

   
Load active Darb policies P01–P05, P12, and P13.
Exclude superseded policy P31.
Split documents into individual sections.
Generate multilingual embeddings using BGE-M3.
Store policy embeddings in ChromaDB.
Retrieve relevant sections using semantic search.
Generate answers using Groq and cite policy sources.
Use Python to calculate refund eligibility and control ticket creation.

4. Technologies Used

Python	Business logic
LangChain	RAG and agent development
Groq (GPT-OSS 120B)	Language generation
Hugging Face (BGE-M3)	Multilingual embeddings
ChromaDB	Vector database
Pydantic	Structured output validation
Google Colab	Development environment

4. Setup and Execution

   
Open the project notebook in Google Colab.
Install the required Python dependencies.
Configure the Groq API key using Colab Secrets.
Load the Darb policy documents.
Initialize the embedding model and ChromaDB.
Run the RAG pipeline and conversational agent.
Test the assistant with Arabic and English questions.

6. Evaluation Results

   
Metric	k = 2	k = 4
Answer correctness	30%	30%
Behavior accuracy	30%	30%
Citation match	20%	20%
Overall pass rate	30%	30%
Evaluation errors	0	0

The results show that further improvements are needed in retrieval accuracy, response quality, and agent behavior.

6. Limitations

   
Retrieval may return partially relevant documents.
Arabic and English retrieval accuracy needs improvement.
Groq API usage is subject to rate limits.
Live trip information depends on official service integration.
Conversational memory requires further development.

8. Future Improvements

   
Improve multilingual retrieval accuracy.
Optimize document chunking and semantic search.
Improve agent tool selection and response quality.
Expand official Darb API integration.
Improve evaluation performance.
Add persistent conversational memory.

9. Conclusion
    
Darb AI Assistant combines Generative AI, RAG, multilingual embeddings, and Python-based business logic to provide bilingual transportation support. It aims to deliver accurate, policy-based answers while ensuring that refund decisions and ticket creation remain controlled by Python.


This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at
[SDAIA Academy](https://github.com/SDAIAAcademy).
