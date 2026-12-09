# Smart Customer Support Agent

An AI-powered customer support agent built with **LangChain**, **Groq**, and **Python**. The agent uses specialized tools to answer customer questions, perform calculations, search the web, and retrieve product information from an online product API.

## Project Overview

The Smart Customer Support Agent is designed to simulate an intelligent customer support assistant for an electronics store.

Instead of relying only on an LLM to answer questions, the agent can select and execute tools based on the customer's request.

## Features

- **Mathematical Calculations:** Performs arithmetic operations using a calculator tool.
- **Discount Calculation:** Calculates discount amounts and final prices.
- **Tax Calculation:** Calculates tax amounts and total prices.
- **Web Search:** Uses Tavily to search for external and up-to-date information.
- **Product Search:** Searches product data by name, brand, description, price, and stock availability.
- **Tool Chaining:** Can use multiple tools sequentially to complete a task, such as finding a product, applying a discount, and calculating tax.

## Tech Stack

- Python
- LangChain
- LangChain Groq
- Groq API
- Tavily Search API
- DummyJSON Products API
- SimpleEval
- Google Colab

## Available Tools

| Tool | Description |
|---|---|
| `calculator` | Evaluates mathematical expressions. |
| `calculate_discount` | Calculates discounts and discounted prices. |
| `calculate_tax` | Calculates tax amounts and final prices. |
| `search_tool` | Searches the web using Tavily. |
| `search_products` | Searches the store's product catalog and filters results. |

## Product Data

Product information is retrieved from the DummyJSON API.

**API Endpoint:**
`https://dummyjson.com/products/category/smartphones`

The current implementation loads 16 sample smartphone products.

The product search tool supports:
- Searching by product name, brand, or description.
- Filtering by maximum price.
- Filtering by stock availability.

> Note: DummyJSON provides sample data for development and testing. The products and inventory do not represent a real store's live catalog.

## Example Use Cases

### 1. Product Search

**Customer:**
"Find an available Samsung phone under $500."

**Agent:**
Searches the product catalog and returns matching products.

### 2. Discount and Tax Calculation

**Customer:**
"A product costs $200. Apply a 10% discount, then calculate 16% tax."

**Agent execution:**
1. Calls `calculate_discount`.
2. Uses the discounted price as input to `calculate_tax`.
3. Returns the final price: **$208.80**.

### 3. Web Search

**Customer:**
"Search the web for the latest smartphone releases."

**Agent:**
Uses Tavily to retrieve external web search results and summarize the information.

## Installation

Install the required dependencies:

```bash
pip install -U langchain langchain-groq simpleeval
pip install -U langchain-tavily
pip install -U requests
```

## Environment Variables

The project requires API keys for Groq and Tavily.

If you are using Google Colab, store your API keys in Colab Secrets:

- `GROQ_API_KEY`
- `TAVILY_API_KEY`

Load them securely:

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
os.environ["TAVILY_API_KEY"] = userdata.get("TAVILY_API_KEY")
```

Never commit API keys or other secrets to GitHub.

## LLM Configuration

The project currently uses Groq with the following model:

```python
llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.2
)
```

## Running the Project

1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Configure your API keys using Colab Secrets.
4. Run the notebook cells in order.
5. Start interacting with the Customer Support Agent.

 Project Status

*Implemented and tested:
*- LLM integration using Groq.
- Calculator, discount, and tax tools.
- Tavily web search integration.
- Product data retrieval using DummyJSON.
- Product search and filtering.
- Tool selection and sequential tool execution.

Planned improvements:**
- Order lookup functionality.
- Store policies and FAQ retrieval.
- Expanding the product catalog beyond smartphones.
- Improving conversation handling and agent reliability.

## Disclaimer

This project is an educational implementation of an AI-powered customer support agent. It uses sample product data and external APIs for demonstration purposes. It is not connected to a real e-commerce store or live customer order database.
