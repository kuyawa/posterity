# Posterity SQL

**Coming soon to the App Store**

> A PostgreSQL client with a schema workbench.

Posterity SQL is a database tool for people who want to understand their database, not just query it. It brings a connection manager, a live dashboard, a tabbed SQL editor with editable results, a schema-aware AI assistant, an interactive schema diagram, and a full table-properties editor into one focused macOS app.

No server handy? Open the built-in, read-only demo database and explore every feature first. When you're ready, connect to your own PostgreSQL 13+ server — local or hosted.

## Features

- **Try it without a server.** Open the demo database and start exploring immediately — read-only, no connection details, no setup. Add your own PostgreSQL 13+ connection whenever you want.
- **Servers, databases, and schemas in one place.** Switch between connections and databases from the sidebar, with tables and views organized by schema.
- **Your database at a glance.** A live dashboard counts databases, schemas, tables, views, indexes, sequences, functions, types, columns, and estimated rows. Health cards cover database size, active connections, tables without a primary key, and slow queries, while the largest-tables list shows where the weight is.
- **Results you can edit.** Run SQL in query tabs and work with the results directly: typed cells, pagination, row counts, a read-only/read-write toggle, and primary-key-based updates. Output is copy-ready.
- **Ask your schema.** A schema-aware AI assistant that understands your tables and columns. Ask it to explain what a schema is for, review a query, or plan a change. Bring your own provider key; conversations are kept in sessions.
- **See the whole shape.** The schema diagram lays out every table and relationship in one view, with zoom and filters so you can focus on what matters.
- **Every detail, in place.** A table-properties editor for columns, types, lengths, arrays, `NOT NULL`, and defaults, plus indexes, constraints, triggers, and generated SQL — with save and revert.

## Screenshots

### Try it without a server
![Posterity SQL start screen offering Add new connection, Go to Dashboard, and Open Demo Database](screenshots/01-main-view.png)

*Open the built-in read-only demo database, add a PostgreSQL connection, or jump straight to the dashboard.*

### Your database at a glance
![Posterity SQL dashboard showing object counts, health cards, and the largest tables](screenshots/02-dashboard.png)

*Schema, object, and row counts plus health checks and the largest tables.*

### Results you can edit
![Posterity SQL query tab with an editable customers data grid](screenshots/03-data-grid.png)

*The SQL editor and editable results grid: typed cells, read/write control, and primary-key updates.*

### Ask your schema
![Posterity SQL AI assistant explaining a schema table by table](screenshots/04-ai-assistant.png)

*The schema-aware AI assistant: ask about your schema, a query, or a plan.*

### See the whole shape
![Posterity SQL schema diagram showing tables and their relationships](screenshots/05-schema-diagram.png)

*The schema diagram: every table and relationship in one view.*

### Every detail, in place
![Posterity SQL table properties editor with columns, indexes, constraints, triggers, and SQL tabs](screenshots/06-properties.png)

*Table properties: column definitions, indexes, constraints, triggers, and SQL in one editor.*

## Requirements

- macOS
- PostgreSQL 13+ for live connections — the demo database needs no server
- Your own AI provider key for the assistant

## Availability

Posterity SQL is coming soon to the App Store. Until then, follow along here or at [kuyawa.net](https://kuyawa.net).

---

Built by [Kuyawa](https://kuyawa.net)
