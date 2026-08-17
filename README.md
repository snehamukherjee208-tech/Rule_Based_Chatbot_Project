<<<<<<< HEAD
# Rule-Based Chatbot

## Task 1: Chatbot with Rule-Based Responses

A beginner-friendly chatbot built with Python and Streamlit. It uses predefined rules, if-else statements, and keyword matching to identify user inputs and generate appropriate responses.

## Features

- Greeting responses
- Name/identity response
- "How are you?" response
- Help response
- Current time response
- Current date response
- Thank-you response
- Goodbye response
- Default response for unknown questions
- Chat history
- Clear chat button
- Simple Streamlit web interface

## Project Structure

```text
Rule_Based_Chatbot/
├── app.py
├── requirements.txt
├── README.md
└── PROJECT_REPORT.md
```

## Requirements

- Python 3.10 or newer recommended
- VS Code
- Internet connection for the first package installation

## Run in VS Code on Windows

### 1. Open the project folder

Open `Rule_Based_Chatbot` in VS Code.

### 2. Open Terminal

Use:

```powershell
Terminal -> New Terminal
```

### 3. Create a virtual environment

```powershell
python -m venv venv
```

### 4. Activate it

PowerShell:

```powershell
venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt:

```cmd
venv\Scripts\activate.bat
```

### 5. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 6. Run the chatbot

```powershell
python -m streamlit run app.py
```

The browser should open automatically. If it does not, open:

```text
http://localhost:8501
```

## Example Questions

Try:

- Hello
- What is your name?
- Who are you?
- How are you?
- Help
- What is the time?
- What is today's date?
- Thank you
- Bye

## How It Works

1. The user enters a message.
2. The message is converted to lowercase.
3. The program checks predefined keywords/patterns.
4. Matching rules return a predefined response.
5. If no rule matches, the chatbot gives a default response.

## Stop the Application

Press:

```text
Ctrl + C
```

in the VS Code terminal.
=======
# Rule_Based_Chatbot_Project
>>>>>>> 31feb86ec1f03c20572202e9a71d0be71f87aacf
