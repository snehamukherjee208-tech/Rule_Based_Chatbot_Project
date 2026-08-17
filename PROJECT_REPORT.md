# PROJECT REPORT
## Task 1: Chatbot with Rule-Based Responses

### 1. Project Title
**Chatbot with Rule-Based Responses**

### 2. Introduction

A chatbot is a software application that communicates with users through natural language. This project develops a simple rule-based chatbot using Python and Streamlit. The chatbot does not use a trained machine-learning model. Instead, it uses predefined rules, if-else statements, and keyword matching to understand common user queries and provide suitable responses.

The project gives a basic understanding of Natural Language Processing (NLP), text preprocessing, pattern matching, decision logic, and conversation flow.

### 3. Problem Statement

Many beginner chatbot projects can be difficult because they require machine-learning models, large datasets, or external APIs. The objective of this project is to build a simple chatbot that can respond to common user inputs using easy-to-understand predefined rules.

### 4. Objectives

- Build a simple interactive chatbot.
- Use if-else statements for decision making.
- Use keyword/pattern matching to identify user queries.
- Provide predefined responses.
- Maintain basic conversation history.
- Create a simple web interface using Streamlit.
- Understand the basic flow of a natural-language conversation.

### 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Web interface |
| Keyword Matching | Identify user intent |
| If-Else Statements | Rule-based decision making |
| VS Code | Development environment |

### 6. System Requirements

#### Hardware
- Computer/laptop
- Minimum 4 GB RAM recommended
- Basic internet connection for installing Streamlit

#### Software
- Windows/Linux/macOS
- Python 3.10 or newer recommended
- VS Code
- Streamlit

### 7. Methodology

The chatbot follows these steps:

**User Input → Text Normalization → Keyword Matching → Rule Selection → Response Generation → Display Response**

First, the user's message is converted into lowercase and extra spaces are removed. The program then checks whether the message contains predefined keywords or patterns.

For example:

- If the input contains "hello", the chatbot returns a greeting.
- If the input contains "your name", it returns its identity.
- If the input contains "time", it returns the current system time.
- If the input contains "bye", it returns a goodbye message.
- If no rule matches, a default response is returned.

### 8. Rule Table

| User Input Pattern | Chatbot Response |
|---|---|
| hello, hi, hey | Greeting |
| your name, who are you | Bot identity |
| how are you | Status response |
| help | Help information |
| time | Current time |
| date, today | Current date |
| thank | Thank-you response |
| bye, goodbye, see you | Goodbye |
| Unknown input | Default response |

### 9. Algorithm

1. Start the application.
2. Display the chatbot interface.
3. Accept user input.
4. Convert input to lowercase.
5. Check the input against predefined rules.
6. If a rule matches, generate its response.
7. Otherwise generate the default response.
8. Display the response.
9. Store the conversation in chat history.
10. Repeat until the application is closed.

### 10. Sample Interaction

**User:** Hello

**Bot:** Hello! How can I help you today?

**User:** What is your name?

**Bot:** I am a simple Rule-Based Chatbot.

**User:** What is the time?

**Bot:** The current time is displayed by the application.

**User:** Bye

**Bot:** Goodbye! Have a great day!

### 11. Advantages

- Easy to understand and implement.
- No training dataset is required.
- Fast response time.
- Easy to modify and add new rules.
- Useful for learning basic chatbot concepts.

### 12. Limitations

- It cannot understand complex language like advanced AI chatbots.
- It depends on predefined keywords and rules.
- It may fail when users use unexpected wording.
- It does not learn automatically from conversations.
- The response quality depends on the rules created by the developer.

### 13. Future Scope

The project can be improved by:

- Adding Natural Language Processing techniques.
- Using NLTK or spaCy.
- Adding intent classification.
- Adding a database.
- Connecting an AI/LLM model.
- Adding voice input and output.
- Adding more conversation categories.
- Deploying the application online.

### 14. Conclusion

The Rule-Based Chatbot successfully demonstrates how predefined rules and keyword matching can be used to create a basic conversational application. The project provides practical knowledge of Python programming, conditional statements, text processing, and Streamlit-based web application development. Although the chatbot is simple, it provides a strong foundation for developing more advanced AI and NLP-based chatbots.

### 15. Learning Outcomes

After completing this project, the developer can understand:

- Basic chatbot architecture.
- Rule-based conversation flow.
- Keyword and pattern matching.
- Python conditional statements.
- Streamlit application development.
- Basic NLP concepts.
- Virtual environment and package management.

### 16. Project Files

- `app.py` — Main chatbot application.
- `requirements.txt` — Required Python package.
- `README.md` — Installation and usage instructions.
- `PROJECT_REPORT.md` — Project documentation.
