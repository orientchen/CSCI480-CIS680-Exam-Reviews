# CSCI 480 / CIS 680 Advanced Databases

## Final Exam Review and Question List — Fall 2026

The final exam review focuses on Weeks 8–14 and excludes topics already tested on the midterm.

### Part I — Multiple Choice and True/False Review

Review these quizzes posted on Canvas:

1. Chapter 10 Quiz — Transaction Management and Concurrency Control. Focus on rollback and savepoints, conflicting operations, serializability, locks, and deadlocks.
2. Chapter 11 Quiz — Database Performance Tuning and Query Optimization. Focus on access paths, indexes, selectivity, and interpreting execution plans.

Also review key concepts from the later lectures and labs:

- **Data warehousing and OLAP.** OLTP and OLAP, fact and dimension tables, grain, star schemas, and materialized views.
- **KDD and data mining.** KDD stages, transaction baskets, frequent itemsets, FP-Growth, support, confidence, and lift.
- **Information retrieval.** Boolean retrieval, TF-IDF, document and query vectors, cosine similarity, precision, and recall.
- **Graph databases and Neo4j.** Nodes, relationships, labels, properties, and Cypher pattern matching.
- **Big data, NoSQL, and MongoDB.** NoSQL data models, documents and collections, embedding and referencing, filters, projections, and basic CRUD.

### Part II — Problem-Solving Questions

Review the post-midterm lectures, examples, labs, notebooks, and assignments. The following questions are representative examples. The actual exam questions may differ, so prepare the related concepts as well.

### 1. Transactions — Savepoints and rollback

Assume accounts A and B start with balances of 100 and 40. In one PostgreSQL transaction, subtract 30 from A, create savepoint `s1`, add 30 to B, roll back to `s1`, and commit.

- Give the final balance of each account.
- Identify the changes undone by the rollback.
- Explain how you would handle the failed credit if the two updates must succeed together.

**Worked solution**

Write down the balances **at the moment the savepoint is created**. Those are the balances you return to when you roll back to `s1`.

| Step | A | B |
| --- | ---: | ---: |
| Start the transaction | 100 | 40 |
| Subtract 30 from A | 70 | 40 |
| Create savepoint `s1` | **70** | **40** |
| Add 30 to B | 70 | 70 |
| `ROLLBACK TO SAVEPOINT s1;` | 70 | 40 |
| `COMMIT;` | **70** | **40** |

The rollback undoes **B’s credit** because it happened after `s1`. A’s debit happened before `s1`, so `COMMIT` makes that debit permanent.

For the last part, treat the transfer as **all or nothing**. If the credit to B fails, issue a full `ROLLBACK;` before committing. That also undoes A’s debit, leaving **A = 100 and B = 40**. This is transaction atomicity.

**Review material:** Week 8 updated lecture **Transaction Management and Concurrency Control** and DataCamp **Part 2 — Rolling Back and Savepoints**, [Exercise 6 — Rolling back with a savepoint](https://app.datacamp.com/campus/courses/transactions-and-error-handling-in-postgresql/rolling-back-and-savepoints?ex=6).

### 2. Concurrency — Conflicts and serializability

In the schedule below, `r` means read, `w` means write, and the subscript identifies the transaction.

```text
r1(A), w1(A), r2(A), w2(B), r1(B)
```

- Identify the conflicting operations and draw the precedence graph.
- Determine whether the schedule is conflict-serializable.
- Separately, suppose T1 holds an exclusive lock on A and requests B, while T2 holds an exclusive lock on B and requests A. Explain what happens and how the database can resolve it.

**Review material:** [Week 8 updated lecture — Transaction Management and Concurrency Control (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33668793), Chapter 10 Quiz, and assigned Chapter 10 problems.

| What to review | Where to find it in the lecture |
| --- | --- |
| Identify conflicts, draw the precedence graph, and determine whether the schedule is conflict-serializable. | **Slide 41, §10-5c — Two-Phase Locking to Ensure Serializability.** In the example without two-phase locking, the lecture shows `T1 → T2` for A and `T2 → T1` for B. The review uses an original read/write schedule and asks you to represent those same conflicting orders as a graph. |
| Explain what happens when T1 holds A and requests B while T2 holds B and requests A. | **Slide 42, §10-5d — Deadlocks.** The diagram shows this exact scenario. **Slide 43** covers deadlock prevention, detection, and avoidance. Chapter 10 Quiz Question 9 also reinforces deadlock detection. |

### 3. Query optimization — Index selectivity

An Orders table has 500,000 rows and one index each on `customer_id` and `status`. An equality filter on one customer matches 20 rows. A filter on status `'shipped'` matches 400,000 rows. Compare how useful the indexes might be for the two filters when the queries retrieve full rows. Explain what evidence you would look for in MySQL `EXPLAIN` and what you would measure to test your prediction.

**Review material:** Week 9 **Query Processing and Query Optimization**, Parts 1 and 2, supplemental notes, and [Parts 2–4 of the Index Selectivity and Query Optimization project PDF](https://github.com/orientchen/CSCI480-CIS680-Index-Optimization-Research/blob/main/project-instructions/Research_Lab_Project.pdf).

The project compares admission-year filters that match 1%, 9%, and 90% of a 500,000-row `Students` table. Apply the same reasoning to the `Orders` example above.

| What to review | Where to find it in the project |
| --- | --- |
| Explain why an index can help when few rows match and why a table scan may be cheaper when most rows match and the query retrieves full rows. | **Parts 2 and 3 — Baseline and add an index.** Compare admission years **2020 (1%)** and **2022 (90%)** before and after adding the B-tree index on `adm_year`. |
| Identify the evidence to look for in the execution plan. | **Parts 2–4.** Check whether MySQL chooses an index lookup or a table scan. Compare the estimated row counts in `EXPLAIN` with the actual row counts in `EXPLAIN ANALYZE`. |
| Measure whether the index helps. | **Part 4 — Compare alternative strategies.** Compare MySQL’s automatic plan with `FORCE INDEX` and `IGNORE INDEX`. Run each strategy five times and compare median execution times. |

[Guided experiments and measurement instructions](https://github.com/orientchen/CSCI480-CIS680-Index-Optimization-Research#2-conduct-the-guided-experiments-parts-24-of-the-pdf)

### 4. OLAP — Grouping and summaries

Given `Sales(region, category, amount)`, use PostgreSQL to compute total sales by region and category, by region alone, and across all rows. Use `ROLLUP` or `GROUPING SETS`. Explain what additional subtotal `CUBE(region, category)` would produce and how `GROUPING()` identifies subtotal rows. If the totals are stored in a materialized view, explain what must happen after new sales are loaded.

**Review material:** Week 10 **Data Warehousing and OLAP Technology**, the OLAP and Data Warehousing assignment, and the [PostgreSQL OLAP labs](https://github.com/orientchen/Advanced-Databases-OLAP).

### 5. Data mining — Frequent itemsets and association rules

Suppose four baskets contain `{bread, milk}`, `{bread, eggs}`, `{bread, milk, eggs}`, and `{milk}`. Compute the support of `{bread, milk}` and the confidence and lift of the rule `bread → milk`. Determine whether the itemset meets a 50% minimum support threshold and explain what the lift says about the rule.

**Review material:** Week 11 **Knowledge Discovery and the KDD Process**, **Data Mining, Association Rules, and SQL**, and the [FP-Growth practice notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Mining-Frequent-Patterns-Progressive-Student.ipynb).

### 6. Information retrieval — Ranking and effectiveness

Use raw term counts for TF and `IDF(t) = ln(N / df(t))`. A collection has 10 documents, and the term “index” appears in 2. The term occurs twice in D1 and once in D2. Compute its TF-IDF weight in each document. Then explain how cosine similarity uses the complete query and document vectors to rank documents.

A search returns 5 documents, 3 of which are relevant. There are 6 relevant documents in the collection. Compute precision and recall.

**Review material:** Week 12 **Information Retrieval** lecture and **Homework: Text Retrieval**, plus the [Term Weighting notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Text-Retrieval-Term-Weighting.ipynb) and the [Similarity and Retrieval Effectiveness notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Text-Retrieval-Similarity-and-Effectiveness.ipynb).

### 7. Neo4j — Cypher patterns

Assume the graph contains `(:Student)-[:ENROLLED_IN]->(:Course)`. Write a Cypher query that returns each student and the titles of their courses, including students with no enrollments. Explain how the results would change if you used a required match for the enrollment pattern.

**Review material:** Week 12 **Graph Databases and Neo4j**, the [Cypher syntax tutorial](https://github.com/orientchen/Advanced-Databases-Neo4j/blob/main/docs/cypher-syntax-tutorial.md), and [Neo4j Cypher Practice](https://github.com/orientchen/Advanced-Databases-Neo4j/blob/main/exercises/README.md).

### 8. MongoDB — Documents and queries

Assume the `orders` collection contains documents with `customerId`, `status`, and `total` fields. Write a `mongosh` query to find pending orders with totals of at least 100 and return only `customerId` and `total`, omitting `_id`. Explain one reason to embed line items within an order document and one reason to reference customer information separately.

**Review material:** Weeks 13–14 **NoSQL Databases and Big Data Storage Systems**, **Learn MongoDB with Code Examples**, and the [MongoDB hands-on lab](https://github.com/orientchen/Advanced-Databases-NoSQL-MongoDB/blob/main/exercises/lab.md).

## Preparation

Review the Chapter 10 and 11 quizzes, the relevant lectures, and the post-midterm exercises and assignments. Practice solving problems independently. Show your calculations, trace query results, and explain your reasoning.
