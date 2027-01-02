# Get Answers from Your PostgreSQL Database( or any databases) in Plain English with IBM Bob and DBHub


Overview

The problem: To get an answer from a database, you need to know SQL, understand the table and column names, and have the right tools installed. For anyone who isn't a database expert, this takes time and gets in the way of the real work..
Your data has the answers, but getting them isn't easy. You need to:

- Know SQL
- Remember table and column names
- Set up and open the right tools

For anyone who isn't a database expert, a simple question turns into a time-consuming task

The solution: With IBM Bob and the DBHub MCP server, you can ask questions in plain English, like "Show me the top 4 users". Bob writes the SQL, runs it on your database and shows you the results.

In this demo, you will see how to:

Connect IBM Bob to a PostgreSQL database in a few lines of configuration
Explore a database schema by asking questions
Query, filter and summarize data without writing SQL
Keep access safe with read-only permissions
Key terms

| Term | Simple Explanation |
|------|--------------------|
| **IBM Bob** | The AI assistant you talk to. It understands your request and writes the SQL. |
| **MCP (Model Context Protocol)** | A standard way for AI assistants to connect to external tools and data, like a USB port for AI. |
| **DBHub** | An MCP server that acts as the bridge between Bob and your database. |
| **PostgreSQL** | The database that stores the data and runs the query. |




Example

| Step | What Happens |
|------|--------------|
| **You type** | "Show me all active users" |
| **Bob writes** | `SELECT user_id, username, email, first_name, last_name, is_active, created_at, updated_at FROM users WHERE is_active = true ORDER BY user_id;` |
| **DBHub runs** | Sends the SQL to PostgreSQL unchanged |
| **You get** | A table with 4 rows |


## What this demo shows

Ask a question in natural language. Bob writes the SQL, DBHub runs it against PostgreSQL, and Bob presents the result.

```mermaid
flowchart LR
    U[You] -->|plain-English question| B[Bob]
    B -->|MCP tool call: SQL| D[DBHub<br/>local MCP server]
    D -->|SQL over connection string| P[(PostgreSQL)]
    P -->|rows| D
    D -->|JSON| B
    B -->|answer / table / diagram| U
```

**Important:** DBHub does not use an LLM and does not generate queries. It only executes the SQL it receives and returns the results. The SQL is written by Bob.

## DBHub tools used

| Tool | Purpose |
|---|---|
| `search_objects` | Explore schemas, tables, columns, indexes, functions |
| `execute_sql` | Run SQL queries |

## Setup

### Prerequisites
- Bob with a workspace folder open
- Node.js 22.5 or later (`node --version`)
- A PostgreSQL database and its connection details

### 1. Set the connection string

Keep credentials out of config files by using an environment variable:

```bash
export DBHUB_DSN='postgresql://USERNAME:PASSWORD@HOST:5432/DATABASE?sslmode=require'
```

- URL-encode special characters in the password (`@` → `%40`, `/` → `%2F`, `%` → `%25`).
- Add the line to `~/.zshrc` to keep it permanently.
- Fully quit Bob and relaunch it from a terminal that has the variable set. Bob only reads variables that existed when it started.

### 2. Register DBHub in Bob

Add this to `.bob/mcp.json` (this workspace) or `~/.bob/settings/mcp.json` (all workspaces). If the file already exists, add `dbhub` to the existing `mcpServers` object.

```json
{
  "mcpServers": {
    "dbhub": {
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub@latest", "--transport", "stdio", "--dsn", "${env:DBHUB_DSN}"],
      "timeout": 60000
    }
  }
}
```

### 3. Verify

Open the MCP panel in Bob and check that `dbhub` shows as connected. Then ask: *"Show me all tables."*

## Demo data model

```mermaid
erDiagram
    users ||--o{ user_contacts : "has (ON DELETE CASCADE)"
    users ||--o{ user_market_segments : "assigned to (user_id)"

    users {
        bigint user_id PK
        varchar username UK
        varchar email UK
        varchar password_hash
        varchar first_name
        varchar last_name
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    user_contacts {
        bigint contact_id PK
        bigint user_id FK
        varchar phone_number
        varchar address_line1
        varchar address_line2
        varchar city
        varchar state
        varchar postal_code
        varchar country
        boolean is_primary
        timestamptz created_at
        timestamptz updated_at
    }

    user_market_segments {
        bigint segment_id
        bigint user_id
        varchar segment_name
        varchar description
        timestamptz assigned_at
        timestamptz created_at
        timestamptz updated_at
    }
```

> The `users` and `user_contacts` structure and keys were read from the database catalog. For `user_market_segments`, column names were read from the database. Its types and the link to `users` via `user_id` were not verified.

## Example prompts

| Prompt | What happens |
|---|---|
| "Show me all tables" | `search_objects` lists the tables in `public` |
| "Create an ER diagram" | Reads columns and keys, then draws a Mermaid diagram |
| "Fetch all contact details for user johndoe" | Joins `users` to `user_contacts` |
| "Fetch user johndoe contact and market segment" | Combines contacts and market segments for one user |

### Sample result: contacts for `johndoe`

| Contact | Primary | Phone | Address |
|---|---|---|---|
| 1 | Yes | +1-555-0101 | 123 Market St, Apt 4B, New York, NY 10001, USA |
| 2 | No | +1-555-0102 | 456 Business Blvd, Suite 100, New York, NY 10002, USA |

### Sample result: market segments for `johndoe`

| Segment | Description |
|---|---|
| VIP | High lifetime value customer with frequent purchases |
| Early Adopter | Enrolled in beta programs and tech previews |

## Security notes

- **Use a least-privilege database user.** For a demo, a user with only `SELECT` is enough.
- **Read-only mode is not enabled by default.** With only `--dsn`, `execute_sql` can run write statements. DBHub can be configured read-only through a `dbhub.toml` file. See the [DBHub docs](https://dbhub.ai/docs/config/toml).
- **Keep secrets out of version control.** Do not commit the connection string or put plain-text passwords in `mcp.json`.
- **Sensitive columns:** avoid returning fields such as `password_hash` in demos.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `dbhub` shows disconnected | `DBHUB_DSN` is not set in Bob's environment. Set it, quit Bob fully and relaunch it from that terminal. |
| Connection or authentication error | Check host, port, user, password encoding and `sslmode`. |
| `npx` or Node errors | Check that Node.js is 22.5 or later. |

## Learn more

- DBHub: https://github.com/bytebase/dbhub
- DBHub docs: https://dbhub.ai
