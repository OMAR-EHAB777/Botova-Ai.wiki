# Welcome to the **Botova-AI** Wiki!
![DALL·E 2024-11-28 10 34 10 - A class diagram and a flowchart diagram representing a chatbot system integrated with an ERP system and HR management features  The class diagram shou](https://github.com/user-attachments/assets/75a35e9c-0537-4243-870e-209c62791350)

Botova-AI is an AI-powered chatbot platform designed to revolutionize how businesses interact with users and manage complex tasks. Whether it's streamlining HR operations, handling customer queries, or generating dynamic reports, Botova-AI leverages advanced natural language processing (NLP) and machine learning to create adaptive, context-aware chatbots. These bots continuously evolve with each interaction, offering smarter, more relevant responses.

This wiki serves as the central place for documenting the Botova-AI project. Here, you will find detailed explanations, usage guides, a roadmap, and more. We hope this will help contributors, developers, and users to better understand the platform and make meaningful contributions.

## Project Overview

Botova-AI combines different types of chatbots for various purposes:

- **Conversational Bot**: Handles basic chat interactions using OpenAI's language models.
- **RAG Bot (Retrieval-Augmented Generation)**: Enhances responses by fetching data from a knowledge base using FAISS for efficient document retrieval.
- **Tool Bot**: Integrates with external tools, such as ERP and HR systems, to handle specific tasks like managing vendor data, payroll, and HR queries.

## Current Status

Botova-AI is actively being developed and is already functional with core features, including:
- A FastAPI backend serving chatbot requests
- A dynamic frontend for interacting with different types of bots
- Basic integration with HR-related systems (e.g., policies, payslips)
- Implementation of dynamic text-to-SQL queries for generating reports

## Roadmap

### Current Phase:
- Focus on completing tool integrations and refining the user interface.
- Scaling the platform for use in larger applications and for future SaaS deployment.

### Future Phases:
- Expand NLP capabilities to handle more complex user queries.
- Add additional tool integrations (weather APIs, order systems, etc.).
- Enhance chatbot capabilities with real-time data analytics.
- Develop a more user-friendly UI with advanced features.

## How to Use Botova-AI

### 1. Setup
Follow the setup guide in the [[ReadMe](https://github.com/OMAR-EHAB777/Botova-Ai/blob/master/Readme.md)) for detailed instructions on how to get Botova-AI running locally. The process involves setting up a Python environment, installing dependencies, and running the FastAPI server and frontend UI.

### 2. Chatbot Interaction
- **Conversational Bot**: Engage in basic conversations with the bot to see how it responds to general queries.
- **RAG Bot**: Ask questions related to document retrieval and see how it searches relevant chunks from the knowledge base.
- **Tool Bot**: Use specific tools integrated with the platform (e.g., ERP, HR systems) to perform tasks like querying vendor data or requesting a payslip.

### 3. Customize and Contribute
Feel free to explore and customize the bots. Contribute by:
- Adding new tools and integrations
- Improving the user interface
- Enhancing the underlying algorithms and systems

For contributing guidelines, please refer to the [Contributing Page](https://github.com/OMAR-EHAB777/Botova-Ai/wiki/Contributing-to-Botova%E2%80%90AI).

## Links to Important Resources

- [GitHub Repo](https://github.com/OMAR-EHAB777/Botova-Ai.git)
-[Installation Instructions](https://github.com/OMAR-EHAB777/Botova-Ai/blob/master/Readme.md)
[Roadmap](https://github.com/users/OMAR-EHAB777/projects/1?pane=info&statusUpdateId=66999)

## License

Botova-AI is open-source and available under the [MIT License](LICENSE).

