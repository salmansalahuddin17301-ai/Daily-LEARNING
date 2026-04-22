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

### What are PROMPTS?
Prompts are the structured instructions we give to an LLM. They **shape the model's output** by telling it **what role to play, what contet to consider, and how to respond**. In LangChain, prompts are modular and reusable, which makes them powerful for building consistent workflows.

### Types of Prompt in LangChain
1. **String Prompt Templates**
- Definition: Simple text templates with place holders.
- Example: 
from langchain.prompts import PromptTemplate
prompt = PromptTemplate(
  input_variables = ["topic"],
  template = "Explain {topic} in simple terms."
  )
- Use Case: Quick one-shot instructions, like summarization or definition tasks.
- Reflection: These are the most basic prompts-easy to start with, but limited in flexibility.
  
2. **Chat Prompt Templates.**
- Definition: Structured prompts for chat models, using roles (system, human, ai
- Example:
from langchain_core.prompts import ChatPromptTemplate
prompt = ChatPromptTemplate.from_messages([
("system", "You area a helpful tutor."),
("human", "{question}")
]) 
- Use Case: Conversational agents, where context and role matter.
- Reflection: Chat prompts are the modern standard since most LLMs are chat-based. They allow richer context and history.
  
3. **Few-Shot Prompts**
- Definition: Prompts that include examples of input -> output pairs to guide the model.
- Example:
template = """ Translate English to French: English: Hello
French: Bonjour

English: {input}
French: 
"""
- Use Case: Teaching the model a pattern (translation, classification, formatting).
- Reglection: Few-shot prompts reduce errors by showing the model how to respond, not just what to respond.
  
4. **Zero-Shot Prompts**
- Definition: Prompts with no examples, just instructions.
- Examples:
  "Summarize this paragraph in one sentence: {texts}"
- Use Case: When the task is simple or the model is strong enough to infer instructions.
- Reflection: Zero-shot is faster but riskier-sometimes the model misunderstands without examples.
  
5. **Dynamic Prompts**
- Definition: Prompts that change based on runtime variables or external data.
- Example:
  A chatbot that inserts today's date or a user's name into the prompt automatically.
- Reflection: Dynamic prompts make applications feel personalized and context-aware.
  
6. **Composite Prompts**
- Definition: Combining multiple prompt templates into one workflow.
- Use Case: For multi-step tasks like: summarize->analyze sentiment->generate recommendations.
- Reflection: Composite prompts are building blocks for chains and agents.

-----------
### Why Prompts Matter
- They control accuracy and consistency.
- They reduce ambiguity in outputs.
- They are the first step toward safe orchestration (clear instructions = fever silent features).

-----------
### Reflection
Today I studied prompt engineering in LangChain.
- I learned there are multiple types: string, chat, few-shot, zero-shot, dynamic, composite.
- I realised that chat prompts are the most relevant today since modern LLMs are chat-based.
- My next step: experiment with few-shot prompts to see how examples improve reliability in tasks like classification or translation.
