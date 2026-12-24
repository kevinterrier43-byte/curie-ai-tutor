# Illustrative sample run: SQL aggregation

> Synthetic teaching fixture, not an actual past chat or a measured evaluation. The exchanges, roadmap and outputs below illustrate Curie's intended workflow using fictional data.

## Request

> SQL aggregation

## 1. Course roadmap

**Learning goal:** use aggregate functions to summarize tabular data, reason about grouping, and apply the concepts to a small reporting problem.

| Lesson | Focus | Estimated time (illustrative) |
|---|---|---|
| 1 | Foundations: tables, rows, filtering and aggregate functions | 25 min |
| 2 | Grouped aggregation: GROUP BY and COUNT | 35 min |
| 3 | Filtering grouped results with HAVING | 30 min |
| 4 | Guided project: a simple order-summary report | 40 min |

**Practice environment:** an isolated SQLite database, a SQL editor or CLI and synthetic order records. Each lesson is intended to build toward the final reporting project. Times are estimates, not recorded durations.

## 2. Hands-on lab

**Lesson 2 of 4:** use GROUP BY and COUNT to count orders per customer.

Create a new, isolated SQLite database for this exercise. Use the following starter data:

```sql
CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT);
INSERT INTO orders VALUES (1,'A'),(2,'A'),(3,'B');
```

Verify the fixture with `SELECT COUNT(*) FROM orders;` (expected count: 3). No external or production data is involved.

**Attempt prompt:** Write a query returning one row per customer. The expected result is A = 2, B = 1. Try it before reading the feedback.

## 3. Learner attempt and feedback

**Simulated attempt:**

```sql
SELECT customer, COUNT(*) FROM orders;
```

**Feedback:** In SQLite, this query aggregates the entire table rather than producing a count for each customer group. A customer value without GROUP BY does not identify which group the count belongs to. What clause divides the rows into groups?

Ask the learner to retry. The tutor should base its response on the query or actual output shared, not assume that the learner executed it.

### Reference solution (read after attempting)

```sql
SELECT customer, COUNT(*) AS order_count
FROM orders
GROUP BY customer
ORDER BY customer;
```

Expected rows:

| customer | order_count |
|---|---:|
| A | 2 |
| B | 1 |

The expected rows are derived from the fixture; no runtime execution or learner result is claimed. A next challenge is to keep only customers with more than one order.

## 4. Compact reference

An illustrative excerpt of the reference sheet produced from this lesson:

| Concept | Recall and application |
|---|---|
| COUNT(*) | Counts rows, regardless of nullable fields |
| GROUP BY | Produces one aggregate result per group |
| WHERE | Filters individual rows before aggregation |
| HAVING | Filters groups after aggregation |
| Common mistake | Selecting an ungrouped identifier alongside an aggregate |

This is a Markdown example of the content, not a rendered or print-verified A4 sheet. See [real learning artifacts](real-learning-artifacts.md) for the existing printable output evidence.

## Progress update (proposed)

A future structured record could capture the current lesson, the observed grouping misconception, the next task (HAVING), and a later retrieval question. This is not a saved production record or a claim that cross-chat persistence is implemented. See [sample progress JSON](../schemas/sample-progress.json).
