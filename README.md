# Natural Language SQL Agent using IBM Granite and LangChain

## Project Overview
This project demonstrates how to build a Natural Language SQL Agent using IBM Granite LLM, LangChain, and MySQL. It allows users to interact with a relational database using natural-language questions instead of writing SQL queries manually.

## Objectives
- Integrate IBM Granite LLM using IBM watsonx.ai.
- Connect Python applications to a MySQL database.
- Build an intelligent SQL Agent using LangChain.
- Convert natural-language questions into SQL queries.
- Retrieve meaningful insights from database tables.

## Technologies Used
- Python
- IBM watsonx.ai
- IBM Granite 4
- LangChain
- MySQL
- SQLAlchemy
- MySQL Connector
- argparse

## Architecture
1. User enters a natural-language question.
2. IBM Granite processes the question.
3. LangChain SQL Agent generates the appropriate SQL query.
4. MySQL executes the query.
5. The agent returns the result in natural language.

## Database
**Chinook Database**

Example tables:
- Album
- Artist
- Customer
- Employee
- Invoice
- Playlist
- PlaylistTrack

## Example Queries
- How many albums are there in the database?
- Describe the PlaylistTrack table.
- How many employees are there?
- Which country's customers spent the most?
- Join Artist and Album tables.

## Installation

```bash
pip install -r requirements.txt
```

Configure your IBM watsonx.ai and MySQL credentials using environment variables in a local `.env` file.

## Execution

```bash
python3 sql_agent.py --prompt "How many albums are there?"
```

## Learning Outcomes
- Natural Language Processing for database interaction.
- Large Language Model integration.
- SQL Agent development.
- Database connectivity.
- Prompt-based query execution.

## Acknowledgement
Developed as part of the Coursera / Skills Network lab: Build a Natural Language SQL Agent.

## Author
Anuksha Karthik
