# Daily-LEARNING
Daily log of my learning journey in AI, coding, and research.
# April 21, 2026 - Learning Log

## Topic: langChain - Framework for LLM Applications

### What is LangChain?
LangChain is a framework designed to help developers build applications powered by Large Language MOdels (LLMs). It provides tools to connect models with external data sources and manage complex reasoning workflows.
-----

### Core Parts of LangChain
1. **LLMs**
 - The Foundation: models like GPT, Claude or local open-source models.
 - LangChain standarizes how you call them.
     
2. **Prompts**
 - Templates for structuring input to the model.
 - Helps reuse and manage prompts consistently.

3. **Chains**
 - Sequences of calls (LLMS + tools).
 - Example: take user input -> searchdocs -> summarize -> return answer.

4. **Agents**
 - Dynamic decision-makers.
 - They choose which tools or actions to use based on the query.
 - Useful for flexible workflows like Question Answering or task automation.

5. **Memory**
- Stores context across interactions.
- Enables chatbots to "remember" previous conversation turns.

6. **Tools & Integrations**
 - Connects to APIs, databases, search engines, or custom functions.
 - Expands what the LLM can do beyond text generation.

----------

### Why It Matters
- Makes building AI apps modular and reusable.
- Supports **observability** (tracking what happens step-by-step).
- Helps avoid silent failures by structuring workflows clearly.
- widely adopted in industry, so learning it shows practical readiness.

---------

### Reflection
Today, I explored LangChain's architecture.
- I understood how  **Chains** and **Agents** differ (static vs dynamic).
- I realised **Memory** is key for conversational AI.
- I also learned that the older 'LLMChain' is no longer supported.
- **Next Step:** trying a small code demo using **Chat Models** (Cerebras; llama3.1-8b) with structured prompts, since modern LLMs are chat-based and support conversation history.

- -------



-----------
### Reflection
Today I studied prompt engineering in LangChain.
- I learned there are multiple types: string, chat, few-shot, zero-shot, dynamic, composite.
- I realised that chat prompts are the most relevant today since modern LLMs are chat-based.
- My next step: experiment with few-shot prompts to see how examples improve reliability in tasks like classification or translation.
