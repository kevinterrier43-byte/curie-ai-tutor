# Intended learning loop: SQL aggregation
Synthetic teaching fixture, not an actual past chat.
## Objective
Use GROUP BY and COUNT to count orders per customer. Practice with an isolated SQLite database, no external data.
```sql
CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT);
INSERT INTO orders VALUES (1,'A'),(2,'A'),(3,'B');
```
## Attempt prompt
Write a query producing A = 2, B = 1. Try it before reading the feedback.
## Simulated attempt and feedback
Attempt: SELECT customer, COUNT(*) FROM orders;
Feedback: this aggregates the entire table, rather than producing each customer group. What clause divides rows into groups? Ask the learner to retry.
## Reference solution
```sql
SELECT customer, COUNT(*) AS order_count
FROM orders GROUP BY customer ORDER BY customer;
```
Expected rows: A | 2; B | 1. These are derived from the fixture; no runtime has been claimed.
## Progress update (proposed)
Record the lesson, observed mistake, next task (HAVING), and a later retrieval question. See the sample progress JSON.
