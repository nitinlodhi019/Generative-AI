# Generative-AI using LangChain

## LangChain

LangChain is an open-source framework that helps developers build applications powered by large language models (LLMs) by providing tools and components to connect them with data and other systems. It simplifies creating complex AI applications by handling the "orchestration," which involves chaining together components like prompts, data sources, and LLMs to form workflows. This allows applications to be context-aware and interact with external data and tools beyond what the LLM alone can do. 

### Key features and capabilities

* **Connects LLMs to data:** LangChain enables LLMs to access external data sources, databases, and APIs, allowing them to use specific, up-to-date information without retraining.
* **Simplifies complex workflows:** It provides "chains" to sequence calls to LLMs, tools, and other steps, making it easier to build multi-step processes like summarizing text and then generating a title from the summary.
* **Offers ready-to-use components:** It provides pre-built components for common tasks, reducing the need for developers to build everything from scratch.
* **Adds memory:** LangChain includes memory components that allow applications to remember past interactions, making conversations more coherent and intelligent over time.
* **Facilitates agent development:** It allows developers to build "agents" that can use tools to take actions and reason about a plan of action to achieve a goal.
* **Model agnostic:** The framework is designed to work with various LLM providers, so developers can experiment with different models.
* **Provided in multiple languages:** LangChain is available as libraries for Python and JavaScript. 
### Why use LangChain?

  * **To build more powerful AI applications:** It's used to create sophisticated applications like intelligent chatbots, advanced question-answering systems, and automated data analysis tools.
  * **To improve LLM performance:** It helps improve the customization, accuracy, and relevancy of LLM-generated information.
  * **To integrate LLMs with existing systems:** It provides a standardized way to integrate LLMs with external frameworks and data.

### Applications of LangChain

**1. Conversational AI and Chatbots:**
  * **Advanced Chatbots and Virtual Assistants:** Building sophisticated chatbots that can maintain context across multiple turns, answer complex questions, and engage in natural, human-like conversations by integrating LLMs with memory and external knowledge sources.
  * **Customer Service Automation:** Creating AI-powered customer service agents that can handle inquiries, resolve issues, and provide information efficiently, improving customer experience. 

**2. Question Answering Systems:**
  * **Document Question Answering:** Developing systems that can retrieve and synthesize information from specific documents (e.g., PDFs, research papers, internal company documentation) to provide precise answers to user queries, eliminating the need for manual searching.
  * **Knowledge Management Systems:** Organizing and retrieving company knowledge by linking LLMs with various data sources, enabling intelligent search, summarization, and recommendations. 

**3. Content Generation and Summarization:**
  * **Document Summarization:** Automatically generating concise summaries of long texts, such as articles, reports, emails, or legal documents.
  * **Automated Content Creation:** Assisting in the generation of various types of content, from marketing copy to creative writing.

### Components of langchain

<img width="1221" height="637" alt="image" src="https://github.com/user-attachments/assets/c9120ff1-e92a-4607-a3aa-c7f17fa379cd" />

**1. Models:**
Interfaces to LLMs or embedding models (OpenAI, HuggingFace, etc.). They generate text or vector embeddings.

**2. Prompts:**
Templates and structures for how input is framed before sending to a model. Includes PromptTemplates and ChatPromptTemplates.

**3. Chains:**
Pipelines where multiple steps run in sequence (e.g., prompt → model → output parser). Used to build workflows.

**4. Memory:**
Stores past interactions so the model can use conversation history or long-term context.

**6. Agents:**
Decision-making systems that select which tools to use and in what order, based on the prompt and context.
