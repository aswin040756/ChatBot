# ChatBot Project

## Project Description

This project is a simple Python-based chatbot that runs in the VS Code terminal.

The chatbot can:
- Respond to user messages using keywords.
- Store conversations using a ChatBot class.
- Add messages using the add_message() function.
- Generate replies using the get_reply() function.
- Save chat history in a JSON file.
- Load previous chat history when the program starts.
- Handle a missing chat history file.
- Read student details from a CSV file.
- Calculate the average, highest, and lowest student marks.
- Store chatbot settings in a .env file.

## Technologies Used

- Python
- JSON
- CSV
- python-dotenv
- Visual Studio Code

## Project Structure

```text
ChatBot_Project/
│
├── main.py
├── students.csv
├── .env
├── chat_history.json
└── README.md
```

## Installation

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

During installation, select:

Add Python to PATH

### Step 2: Install Required Package

Open the VS Code terminal and run:

```bash
python -m pip install python-dotenv
```

### Step 3: Configure the Bot

Create a `.env` file and add:

```env
BOT_NAME=StudyBot
```

You can change the bot name as required.

## Students CSV File

Create a file named `students.csv`.

Example:

```csv
name,roll_no,marks
Aswin,101,85
Priya,102,90
Kavin,103,75
Dharshini,104,95
```

## How to Run

Open the project folder in VS Code.

Run the following command in the terminal:

```bash
python main.py
```

If Python is installed using the Windows launcher, use:

```bash
py main.py
```

## Chatbot Commands

The chatbot responds to the following keywords:

| User Message | ChatBot Reply |
|---|---|
| hi | Hello! I am StudyBot. |
| hello | Hello! I am StudyBot. |
| name | My name is StudyBot. |
| how are you | I am fine! How can I help you? |
| student | I can help you with student information. |
| bye | Goodbye! Have a nice day. |

## Student Summary

The program reads the student details from `students.csv` and displays:

- Total number of students
- Average marks
- Highest marks
- Lowest marks

## Chat History

The chatbot saves conversations in:

`chat_history.json`

Example:

```json
[
    {
        "role": "user",
        "content": "hi"
    },
    {
        "role": "assistant",
        "content": "Hello! I am StudyBot."
    }
]
```

The chat history is automatically created when the program runs for the first time.

## Functions

| Function | Description |
|---|---|
| `add_message()` | Adds a message to chat history |
| `get_reply()` | Generates a chatbot response |
| `save_history()` | Saves chat history to JSON |
| `load_history()` | Loads previous chat history |
| `student_summary()` | Reads CSV and calculates student statistics |

## Output

The program displays chatbot responses and student statistics in the VS Code terminal.

## Conclusion

This project demonstrates Python classes, functions, file handling, JSON, CSV, and environment variables by creating a simple chatbot with student data analysis.
