# Netflix Graph Explorer 🎬

A Python-based data pipeline that loads the Netflix titles dataset into a **Neo4j graph database**, modeling movies, people, categories, countries, and types as interconnected nodes — enabling graph queries like shortest-path between actors/directors.

## Overview

This project transforms a flat CSV dataset into a richly connected property graph, allowing you to explore relationships such as:
- Which actors have worked together?
- What is the shortest connection between two people via shared films?
- Which countries produce the most content in a given category?

## Graph Schema

```cypher
(Person)-[:ACTED_IN]->(Movie)
(Person)-[:DIRECTED]->(Movie)
(Movie)-[:IN_CATEGORY]->(Category)
(Movie)-[:FROM]->(Country)
(Movie)-[:IS_TYPE]->(Type)
```

## Requirements

- Python 3.8+
- Neo4j Desktop (local instance on `bolt://localhost:7687`)
- Dataset: [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) (`netflix_titles.csv`)

Install dependencies:

```bash
pip install pandas numpy py2neo neo4j matplotlib pyvis
```

## Setup

1. Start your Neo4j Desktop instance and note your credentials.
2. Place `netflix_titles.csv` in the project directory.
3. Update the connection settings in the script:

```python
driver = GraphDatabase.driver(
    "bolt://localhost:7687", auth=("neo4j", "your_password")
)
```

4. Update the CSV path:

```python
df = pd.read_csv(r"path/to/netflix_titles.csv")
```

## Usage

Run the pipeline to load all data:

```bash
python netflix_graph.py
```

The script will:
1. Clear any existing graph data
2. Create `Movie` nodes from the CSV
3. Extract and link `Person` nodes (actors and directors)
4. Extract and link `Category`, `Country`, and `Type` nodes

Expected output:

```
1
✅ Done in 0.12s
🎬 Movies loaded in 3.45s
✅ Done in 8.21s
...
🎉 finished!
```

## Example Queries

Run these in Neo4j Browser or Desktop after loading data.

**Find co-actors on the same movie:**

```cypher
MATCH (p1:Person)-[r1:ACTED_IN]->(m:Movie)<-[r2:ACTED_IN]-(p2:Person)
WHERE p1 <> p2
RETURN p1, r1, m, r2, p2
LIMIT 10
```

**Find shortest path between two people:**

```cypher
MATCH (a:Person {name: "Kanwaljeet Singh"}),
      (b:Person {name: "Nick Nolte"}),
      p = shortestPath((a)-[:ACTED_IN|DIRECTED*]-(b))
RETURN p
```

**Count nodes by type:**

```cypher
MATCH (n) RETURN labels(n), count(n)
```

## Visualization

To render the shortest path as an interactive graph in Python:

```python
who_be_present_with_graph('Kanwaljeet Singh', 'Nick Nolte')
# Outputs: Kanwaljeet_Singh_to_Nick_Nolte.html
```

Open the generated `.html` file in any browser to explore the path interactively.

## Notes

- The `director` field is not split on commas — films with multiple directors will create a single merged node using the full string.
- The `WHERE` relationship was renamed to `FROM` for clarity: `(Movie)-[:FROM]->(Country)`.
- Neo4j free sandbox expires after ~3 days; re-run the pipeline after creating a new instance.
