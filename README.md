
# Improved Fashion RAG System
## Overview
Enhanced Fashion Retrieval-Augmented Generation system with proper column mapping, structured prompts, and comprehensive evaluation metrics.

## Key Improvements
Fixed column name mapping to actual CSV structure
Enhanced prompt engineering with structured metadata
Comprehensive API key validation
Automated evaluation system
Better error handling and logging
Detailed documentation
## Setup Instructions
Install dependencies:
pip install chromadb pandas numpy llama-index llama-index-llms-openai llama-index-embeddings-huggingface llama-index-vector-stores-chroma scikit-learn
Set OpenAI API key:
import os
os.environ["OPENAI_API_KEY"] = "your-key-here"
Run the system:
rag, results = main()
Architecture
Data Loading -> Document Enhancement -> Vector Indexing -> Query Processing -> LLM Generation

## Evaluation Metrics
Quality Score: Keyword matching + completeness
Response Time: Query processing speed
Keyword Coverage: Relevance to user query
## Usage Examples
"Show me cotton shirts for men under Rs.2000"
"What U.S. Polo Assn products are available?"
"I need formal wear for office"
