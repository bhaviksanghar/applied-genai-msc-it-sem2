# Applied Generative AI and AI Engineering

**Program:** M.Sc.IT (Faculty of Information, Communication and Technology)  
**Semester:** 2  
**Type:** Compulsory  

---

## Course 1: Theory

| Attribute | Details |
| :--- | :--- |
| **Course Code** | *TBA* |
| **Course Name** | Applied Generative AI and AI Engineering |
| **Credits** | 03 |
| **Teaching Scheme** | Theory: 45 hrs \| Practical: 0 hrs |
| **Total Teaching Hours** | 45 |

### Course Outcomes (COs)
After completing this course, students will be able to:
* **CO-1:** Explain the basic concepts of AI, machine learning and generative AI, and describe how large language models work and where they fall short.
* **CO-2:** Write effective prompts using roles, examples, step-by-step instructions and structured output to get reliable results.
* **CO-3:** Develop a simple LLM application in Python using an API, conversation memory and a retrieval-based (RAG) question-answering approach.
* **CO-4:** Build a simple tool-using agent and expose an AI application as a REST API with basic logging of cost and response time.

### Detailed Syllabus

#### Unit 1: Introduction to Generative AI
* AI, machine learning and generative AI: what each means, with simple examples.
* Basic idea of machine learning (training, testing, prediction).
* How large language models (LLMs) work at concept level: tokens, context window, temperature.
* Popular models and tools (hosted and open-source).
* Limitations: hallucination, bias, cost.
* Responsible and safe use of AI.

#### Unit 2: Prompt Engineering
* Structure of a good prompt: role, task, context, format.
* Zero-shot and few-shot prompting.
* Step-by-step prompting.
* Getting structured output (JSON).
* Prompts for common tasks: summarizing, writing, coding help, data extraction.
* Checking and improving AI output.

#### Unit 3: Building LLM Applications with Python
* Calling an LLM through an API from Python.
* System prompts and conversation memory.
* Building a simple chat interface (Streamlit, Gradio, or Flask).
* Embeddings and semantic search (concept).
* Retrieval-Augmented Generation (RAG): building a question-answering chatbot over your own documents.

#### Unit 4: AI Agents and AI Engineering Basics
* Tool (function) calling and the simple agent idea (plan, act, observe).
* Testing and evaluating an AI app: a small test set, scoring answers, comparing prompts.
* Making it reliable and affordable: error handling, retries, caching, token cost.
* Packaging and deploying: serving through FlaskAPI, running in a Docker container, keeping API keys in environment variables.
* Logging and monitoring, plus basic safety: prompt injection, privacy and simple guardrails.

### Teaching Pedagogy
* **CO-1 to CO-4 (Units 1–4):** Seminar, Problem Solving, Examples, Questioning, Experiment, Demonstration.

### Assessment Method (Theory)

#### Continuous Comprehensive Evaluation (40 Marks)
| CO | Marks | Class Test | Assignment | Presentation | Involvement |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **CO-1** | 10 | 5 | 7 | 7 | 6 |
| **CO-2** | 10 | 5 | — | — | — |
| **CO-3** | 10 | 5 | — | — | — |
| **CO-4** | 10 | 5 | — | — | — |

#### Term-End Evaluation (60 Marks)
| CO | Marks | Exam Component |
| :--- | :---: | :--- |
| **CO-1** | 15 | Term End Examination |
| **CO-2** | 15 | Term End Examination |
| **CO-3** | 15 | Term End Examination |
| **CO-4** | 15 | Term End Examination |

### Mapping Matrix of POs, PSOs, and COs (Theory)
*3 = Strong Contribution, 2 = Moderate Contribution, 1 = Slight Contribution, --- = No Significant Contribution*

| COs | PO1 | PO2 | PO3 | PO4 | PO5 | PO6 | PO7 | PO8 | PO9 | PO10 | PO11 | PO12 | PO Avg | PSO1 | PSO2 | PSO3 | PSO4 | PSO Avg |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CO-1** | 3 | 1 | 1 | 1 | 1 | 2 | 1 | 3 | 1 | 2 | 1 | 1 | 1.5 | 2 | 3 | 1 | 2 | 2 |
| **CO-2** | 2 | 2 | 2 | 1 | 1 | 1 | 2 | 3 | 1 | 2 | 1 | 1 | 1.58 | 2 | 3 | 1 | 2 | 2 |
| **CO-3** | 3 | 2 | 3 | 2 | 1 | 1 | 1 | 3 | 1 | 2 | 2 | 2 | 1.92 | 3 | 3 | 2 | 1 | 2.25 |
| **CO-4** | 3 | 2 | 3 | 2 | 1 | 2 | 1 | 3 | 1 | 2 | 2 | 1 | 1.92 | 3 | 3 | 1 | 1 | 2 |
| **Avg** | **2.75** | **1.75** | **2.25** | **1.5** | **1** | **1.5** | **1.25** | **3** | **1** | **2** | **1.5** | **1.25** | **1.73** | **2.5** | **3** | **1.25** | **1.5** | **2.06** |

### References & Learning Resources

#### Books
* *AI Engineering: Building Applications with Foundation Models* by Chip Huyen
* *Hands-On RAG for Production* by Ofer Mendelevitch, Forrest Sheng Bao
* *AI Prompt Engineering Absolute Beginner’s Guide* by Michael Miller
* *Hands-On Large Language Models* by Jay Alammar, Maarten Grootendorst

#### Online Resources
* [YouTube Resource](https://www.youtube.com/watch?v=fZM3oX4xEyg)
* [DeepLearning.AI – ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)

---

## Course 2: Practical / Lab

| Attribute | Details |
| :--- | :--- |
| **Course Code** | *TBA* |
| **Course Name** | Lab Based on Applied Generative AI and AI Engineering |
| **Credits** | 02 |
| **Teaching Scheme** | Theory: 0 hrs \| Practical: 60 hrs |
| **Total Teaching Hours** | 60 |

### Course Outcomes (COs)
After completing this course, students will be able to:
* **CO-1:** Set up a Python environment and API access, make a first LLM call, and observe how different models and settings (temperature, token limit) change the output, including wrong or made-up answers.
* **CO-2:** Apply prompting techniques (roles, zero-shot and few-shot examples, step-by-step instructions and JSON output) to get reliable results for common tasks.
* **CO-3:** Develop LLM applications in Python, including a chatbot with memory and a web interface, semantic search, and a RAG chatbot over documents.
* **CO-4:** Build and test a tool-using agent, evaluate an AI application, and deploy it as a FlaskAPI service in a Docker container with logging, basic safety checks and a mini project.

### Teaching Pedagogy
* **CO-1 to CO-4 (Units 1–4):** Experimental Learning, Demonstration and Guided Practice, Project-Based Learning, Reflective Practice.

### Assessment Method (Lab)

#### Continuous Comprehensive Evaluation (40 Marks)
| CO | Marks | Practical Test | Journal | Viva |
| :--- | :---: | :---: | :---: | :---: |
| **CO-1** | 10 | 10 | 13 | 7 |
| **CO-2** | 10 | — | — | — |
| **CO-3** | 10 | 10 | — | — |
| **CO-4** | 10 | — | — | — |

#### Term-End Evaluation (60 Marks)
| CO | Marks | Exam Component |
| :--- | :---: | :--- |
| **CO-1** | 15 | Term End Examination |
| **CO-2** | 15 | Term End Examination |
| **CO-3** | 15 | Term End Examination |
| **CO-4** | 15 | Term End Examination |

### Mapping Matrix of POs, PSOs, and COs (Lab)
*3 = Strong Contribution, 2 = Moderate Contribution, 1 = Slight Contribution, --- = No Significant Contribution*

| COs | PO1 | PO2 | PO3 | PO4 | PO5 | PO6 | PO7 | PO8 | PO9 | PO10 | PO11 | PO12 | PO Avg | PSO1 | PSO2 | PSO3 | PSO4 | PSO Avg |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CO-1** | 2 | 1 | 2 | 1 | 1 | 1 | 1 | 3 | 1 | 2 | 1 | 1 | 1.42 | 2 | 3 | 1 | 1 | 1.75 |
| **CO-2** | 2 | 2 | 3 | 1 | 1 | 1 | 2 | 3 | 1 | 2 | 1 | 1 | 1.67 | 2 | 3 | 1 | 2 | 2 |
| **CO-3** | 3 | 2 | 3 | 2 | 1 | 1 | 1 | 3 | 1 | 2 | 2 | 2 | 1.92 | 3 | 3 | 2 | 1 | 2.25 |
| **CO-4** | 3 | 2 | 3 | 2 | 1 | 2 | 2 | 3 | 2 | 2 | 3 | 2 | 2.25 | 3 | 3 | 2 | 2 | 2.5 |
| **Avg** | **2.5** | **1.75** | **2.75** | **1.5** | **1** | **1.25** | **1.5** | **3** | **1.25** | **2** | **1.75** | **1.5** | **1.81** | **2.5** | **3** | **1.5** | **1.5** | **2.12** |

### Practical List

| Sr. | Practical (What the student does) | Unit | CO |
| :---: | :--- | :---: | :---: |
| **1** | Set up Python, a virtual environment and API access (key kept in a `.env` file). Make the first LLM call from Python and print the answer. | 1 | CO-1 |
| **2** | Run the same prompt with different temperature and max-token values and with two different models, and note how the output changes. Ask a few trick or unknown questions and record where the model gives wrong or made-up answers. | 1 | CO-1 |
| **3** | Write prompts using role, task, context and format. Rewrite 5 weak prompts into good ones and try them for summarizing, writing and coding help. | 2 | CO-2 |
| **4** | Compare zero-shot and few-shot prompting (for example, classify reviews as positive or negative). Try step-by-step prompting on a simple word problem and compare the results. | 2 | CO-2 |
| **5** | Get output in JSON (for example, extract name, date and amount from a short text), read it in Python, and improve the prompt when the output is wrong. | 2 | CO-2 |
| **6** | Build a terminal chatbot with a system prompt and conversation memory (keep the earlier messages in a list). | 3 | CO-3 |
| **7** | Give the chatbot a web interface using Streamlit or Gradio (or Flask). | 3 | CO-3 |
| **8** | Convert 10 to 15 short sentences into embeddings and build a small semantic search that finds the closest sentence by meaning. | 3 | CO-3 |
| **9** | **RAG step 1:** Load a PDF or text file, split it into chunks, create embeddings, store them in a simple vector store (ChromaDB or FAISS) and retrieve the best chunks for a question. | 3 | CO-3 |
| **10** | **RAG step 2:** Build a question-answering chatbot over your own documents (for example, class notes or a college FAQ) with a web interface, showing the source chunk with each answer. | 3 | CO-3 |
| **11** | Build a simple agent with 2 or 3 tools (calculator, date and time, small lookup) using function calling, and print the plan, act and observe steps. | 4 | CO-4 |
| **12** | Make a test set of 10 questions with expected answers, score the answers of your bot or prompt, and compare two different prompts. | 4 | CO-4 |
| **13** | Add error handling, retry, and caching of repeated questions. Print the token count and approximate cost of each call. | 4 | CO-4 |
| **14** | Serve the app as a REST API with Flask (for example, `POST /ask`) with keys in environment variables. Log response time and cost to a file and add one simple safety check (a prompt-injection test or blocking unsafe words). | 4 | CO-4 |
| **15** | Pack the Flask API in a Docker container (write a `Dockerfile`), run it, and call it using Postman or `curl`. | 4 | CO-4 |
| **16** | **Mini project:** Students pick one idea and combine what they learned: LLM API, good prompts, RAG or a tool, Flask API, logging, one safety check and Docker. | 4 | CO-4 |
