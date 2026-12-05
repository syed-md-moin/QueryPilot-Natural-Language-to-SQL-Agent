
# QueryPilot

A conversational AI task management assistant built with Python, Streamlit, LangChain, LangGraph, and SQLite.

QueryPilot allows users to manage tasks through natural language. Users can create, view, update, and delete tasks by describing what they want to do in a conversational interface.

The application uses an AI agent to interpret requests and execute task operations against a local SQLite database.

## Features

- Natural language task management.
- Create tasks with titles, descriptions, priorities, and due dates.
- Retrieve and filter tasks by status or priority.
- Update existing task details.
- Delete tasks using their task IDs.
- Persistent task storage using SQLite.
- AI-powered tool selection using LangChain.
- Conversational interface built with Streamlit.
- Agent execution and conversation checkpointing using LangGraph.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Interactive chat interface |
| LangChain | AI agent and tool integration |
| LangGraph | Agent execution and conversation checkpointing |
| Groq | Language model inference |
| GPT-OSS 120B | Configured language model |
| SQLAlchemy | Database ORM and query execution |
| SQLite | Local task storage |
| python-dotenv | Environment variable management |

## How It Works

```text
           User Request
                 |
                 v
          Streamlit Chat UI
                 |
                 v
           AI Task Agent
                 |
                 v
         Interpret Request
                 |
                 v
          Select Task Tool
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Create    Retrieve   Update/Delete
       |         |         |
       +---------+---------+
                 |
                 v
         SQLAlchemy ORM
                 |
                 v
           SQLite Database
                 |
                 v
          Agent Response
                 |
                 v
          Chat Interface
```

### 1. Understand the Request

The user enters a task management instruction through the Streamlit chat interface.

### 2. Select the Appropriate Tool

The language model interprets the request and selects the relevant task management operation.

### 3. Execute the Database Operation

The selected tool uses SQLAlchemy to interact with the SQLite database.

### 4. Return the Result

The agent receives the database result and provides a conversational response to the user.

## Example Requests

### Create a Task

```text
Create a high-priority task to complete my project report
by 25 December 2026.
```

### List Tasks

```text
Show me all pending tasks.
```

### Update a Task

```text
Mark task 3 as completed.
```

### Delete a Task

```text
Delete task 5.
```

## Task Status and Priority

### Status

| Value | Description |
|---|---|
| `pending` | Task has not been started |
| `in_progress` | Task is currently being worked on |
| `done` | Task is completed |

### Priority

| Value | Description |
|---|---|
| `low` | Low-priority task |
| `medium` | Normal-priority task |
| `high` | High-priority task |

## Project Structure

```text
QueryPilot-Natural-Language-to-SQL-Agent/
│
├── agent.py
├── app.py
├── database.py
├── tools.py
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| `app.py` | Streamlit interface and chat handling |
| `agent.py` | Agent configuration, model initialization, and system prompt |
| `database.py` | SQLite connection and task model |
| `tools.py` | Task creation, retrieval, update, and deletion tools |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Files excluded from version control |
| `README.md` | Project documentation |

## Getting Started

### Prerequisites

- Python 3.10 or later
- pip
- A Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/syed-md-moin/QueryPilot-Natural-Language-to-SQL-Agent.git
```

### 2. Navigate to the Project Directory

```bash
cd QueryPilot-Natural-Language-to-SQL-Agent
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment.

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual API key.

Keep your API key private and never commit your `.env` file to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

Streamlit will start the application and provide a local URL, usually:

```text
http://localhost:8501
```

Open the URL in your browser to interact with QueryPilot.

## Database

QueryPilot uses SQLite for local task storage and SQLAlchemy to manage database operations.

The database is initialized by the application when the agent starts.

### Task Data

Each task contains the following fields:

| Field | Description |
|---|---|
| `id` | Unique task identifier |
| `title` | Task title |
| `description` | Additional task details |
| `status` | Current task status |
| `priority` | Task priority |
| `due_date` | Optional task deadline |
| `created_at` | Task creation timestamp |

## Configuration

The language model is configured in `agent.py`:

```python
llm = ChatGroq(model="openai/gpt-oss-120b")
```

The model can be changed to another model supported by your Groq account and the installed LangChain integration.

The SQLite database is configured in `database.py`:

```python
DATABASE_URL = "sqlite:///todos.db"
```

## Current Limitations

- The application currently supports task management rather than arbitrary SQL queries.
- The database is local to the application.
- Conversation memory is maintained in memory and is not persisted across application restarts.
- The current implementation uses a fixed conversation thread identifier.
- The application does not currently provide a general-purpose database connection interface.
- AI-generated tool parameters should be validated before database operations.

## Future Improvements

- Implement natural-language-to-SQL query generation.
- Support user-provided database connections.
- Add support for additional SQL databases.
- Display generated SQL queries before execution.
- Introduce a read-only query mode for safer database access.
- Add user-specific conversation sessions.
- Improve database backup and export functionality.
- Add automated tests and improved error handling.

## Security Considerations

- Store API credentials in environment variables.
- Keep `.env` files out of version control.
- Use unique conversation identifiers for separate users.
- Validate user inputs before database operations.
- Require confirmation before destructive operations.
- Avoid exposing database contents or sensitive information in logs.
- Do not expose production databases directly to an AI agent.

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new branch for your changes.
3. Commit your changes with clear messages.
4. Open a pull request describing your improvements.

## License

No license is currently specified in the repository.

If you plan to distribute or allow others to reuse this project, consider adding a license file.

## Author

**Syed Mohammed Moinuddin**

GitHub: [@syed-md-moin](https://github.com/syed-md-moin)

Project Repository: [QueryPilot](https://github.com/syed-md-moin/QueryPilot-Natural-Language-to-SQL-Agent)
