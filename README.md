# PySpark Parser

PySpark Parser converts PySpark transformation code into an interactive data-flow graph. It uses a FastAPI backend for parsing and a React/Vite frontend for editing and visualizing the resulting graph.

## Features

- Converts PySpark assignments into graph nodes and edges.
- Parses common transformations, including `select`, `filter`, `join`, `union`, aggregation, `withColumn`, and `orderBy`.
- Uses Google Gemini as a fallback for statements that the local AST parser cannot resolve.
- Displays graph nodes with operation metadata and supports editing existing nodes.
- Accepts raw PySpark code or previously exported graph JSON.

## Project structure

```text
pyspark_parser_backend/
  backend/
    main.py                 # FastAPI application
    parser/                 # AST, AI fallback, and graph pipeline
  requirements.txt
  test.py                   # Parser durability tests

pyspark_parser_frontend/
  src/
  package.json
  vite.config.js
```

## Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- A Google Gemini API key for AI fallback and node regeneration

## Backend setup

From the repository root:

```bash
cd pyspark_parser_backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `pyspark_parser_backend/.env`:

```dotenv
GEMINI_API_KEY=your_api_key_here
```

Start the API:

```bash
cd pyspark_parser_backend
uvicorn backend.main:app --reload
```

The API will be available at `http://localhost:8000`. Interactive API documentation is available at `http://localhost:8000/docs`.

## Frontend setup

In a separate terminal:

```bash
cd pyspark_parser_frontend
npm install
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`. The frontend proxies `/api` requests to `http://localhost:8000`.

## API

### `POST /parse`

Parses PySpark source code and returns graph nodes and edges.

```json
{
  "code": "df2 = df1.select('id', 'name')"
}
```

### `POST /regenerate`

Regenerates a graph node after its code is edited.

```json
{
  "node": {},
  "base_df": "df1"
}
```

## Tests

Run the backend parser durability tests:

```bash
cd pyspark_parser_backend
python test.py
```

Build the frontend:

```bash
cd pyspark_parser_frontend
npm run build
```
