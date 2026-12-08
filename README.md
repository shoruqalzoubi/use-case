# Smart Customer Support Agent

An AI-powered customer support agent built with **Python, LangChain, and Groq**. The agent understands customer requests, answers general questions, performs calculations, applies discounts and taxes, and searches the web for up-to-date information.

## 1. Project Overview

The Smart Customer Support Agent is designed to assist customers of an online store by handling common questions and performing useful tasks through AI-powered tools.

The agent can understand the customer's request, decide whether a tool is needed, execute the appropriate tool, and provide a clear response.

The project demonstrates the core concepts of **Agentic AI**, including tool calling, autonomous tool selection, and tool chaining.

## 2. Project Objectives

- Build an AI agent for online customer support.
- Integrate an LLM using Groq as the model provider.
- Enable the agent to use external tools.
- Perform mathematical and pricing calculations.
- Search the web for recent and relevant information.
- Implement tool chaining when a task requires multiple tools.
- Improve search quality and evaluate different LLMs.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | Agent creation and tool integration |
| Groq | LLM provider |
| GPT-OSS 120B | Main language model |
| Tavily | Web search |
| SimpleEval | Safe mathematical expression evaluation |
| Google Colab | Development and testing environment |

## 4. Agent Tools

The agent has access to four tools:

### 1. Calculator
Performs mathematical calculations.

Example:
- Calculate 250 × 8.
- Calculate the total of multiple numbers.

### 2. Discount Calculator
Calculates the discount amount and final price after applying a discount percentage.

Example:
- A product costs $200 with a 15% discount.

### 3. Tax Calculator
Calculates the tax amount and final price after applying a specified tax percentage.

Example:
- Calculate 16% tax on a product costing $100.

### 4. Tavily Web Search
Searches the web to retrieve information about topics that require external research or up-to-date information.

Example:
- What are the latest developments in Artificial Intelligence?

## 5. How the Agent Works

1. The customer submits a question.
2. The LLM analyzes the request.
3. The agent decides whether a tool is required.
4. If needed, the agent selects and calls the appropriate tool.
5. The tool executes the requested operation and returns its result.
6. The agent uses the result to generate a final response.

### Tool Chaining

The agent can use multiple tools sequentially to complete a single task.

Example:

**Customer Request:**

"A product costs $200. Apply a 10% discount, then calculate 16% tax on the discounted price."

**Execution:**

1. The agent calls the Discount Calculator.
2. The discounted price is calculated: $180.
3. The agent calls the Tax Calculator.
4. The final price is calculated: $208.80.

This demonstrates how the agent combines multiple tools to complete a task.

## 6. Installation Requirements

Make sure you have:

- Python 3.10 or later.
- A Groq API key.
- A Tavily API key.
- Internet access.

### Install Dependencies

```bash
pip install -U langchain langchain-groq simpleeval langchain-tavily
```

## 7. API Keys Configuration

The project requires API keys from:

- Groq: https://console.groq.com/
- Tavily: https://app.tavily.com/

Set the following environment variables:

```python
import os
import getpass

os.environ["GROQ_API_KEY"] = getpass.getpass(
    "Enter your Groq API Key: "
)

os.environ["TAVILY_API_KEY"] = getpass.getpass(
    "Enter your Tavily API Key: "
)
```

**Important:** Never upload API keys or other secrets to GitHub.

## 8. Run the Project

After installing the dependencies and configuring the API keys:

1. Open the project notebook in Google Colab or Jupyter Notebook.
2. Run the installation and import cells.
3. Initialize the LLM.
4. Define the tools.
5. Configure the system prompt.
6. Create the agent.
7. Run the interactive conversation loop.

The agent will be ready to receive customer questions.

Type `exit` to stop the conversation.

## 9. Example Test Cases

The following examples can be used to test the agent:

| Test | Customer Input | Expected Behavior |
|---|---|---|
| General conversation | Hello, how are you? | Respond without using a tool |
| Mathematical calculation | What is 250 multiplied by 8? | Use Calculator |
| Discount calculation | A product costs $200 with a 15% discount. | Use Discount Calculator |
| Tax calculation | Calculate 16% tax on $100. | Use Tax Calculator |
| Tool chaining | Apply a 10% discount, then 16% tax on $200. | Use two tools sequentially |
| Web search | What are the latest AI developments? | Use Tavily Search |
| Missing information | How much is a bag in your store? | Ask for product details instead of inventing a price |

## 10. Search Quality Improvements

The web search tool is configured to improve the relevance of retrieved information.

The improvement approach includes:

- Using advanced search.
- Limiting the number of returned results.
- Using focused and specific search queries.
- Prioritizing reliable and relevant sources.
- Preferring recent sources for time-sensitive questions.
- Avoiding unsupported claims.

Search results should be checked to ensure the final response is grounded in retrieved information.

## 11. Current Limitations

- The project does not currently connect to a real online store database.
- It cannot retrieve actual order statuses or verify product availability.
- It cannot access real customer or purchase records.
- Store-specific questions require a connected data source.
- Web search results may require manual verification.
- Alternative LLM integrations are planned as part of Milestone 2.

## 12. Future Improvements

- Integrate a product database.
- Add a RAG system to retrieve information from store documents and FAQs.
- Connect the agent to real order information.
- Add more customer support tools.
- Test alternative LLMs and compare their performance.
- Improve search relevance and source reliability.
- Explore LlamaIndex for document indexing and retrieval.

## 13. Project Milestones

### Milestone 1: Basic Agent Development

- [x] Select a use case.
- [x] Select an LLM and provider.
- [x] Identify and implement the tools.
- [x] Write the system prompt.
- [x] Create and test the agent.

### Milestone 2: Agent Enhancement

- [ ] Integrate two alternative LLMs.
- [ ] Improve search quality.
- [x] Add a fourth tool (Tavily Web Search).
- [ ] Create a GitHub repository and upload the project.

**Note:** Search-quality improvements have been proposed and configured, but the updated configuration still needs to be tested.

## 14. Project Learning Outcomes

Through this project, the following concepts are demonstrated:

- Agentic AI fundamentals.
- LLM integration.
- Tool calling.
- Tool selection and execution.
- Sequential tool usage (Tool Chaining).
- Web search integration.
- System prompt design.
- Interactive AI applications.

---

**Project Name:** Smart Customer Support Agent  
**Language:** Python  
**Framework:** LangChain  
**LLM Provider:** Groq  
**Search Provider:** Tavily  
**Development Environment:** Google Colab
