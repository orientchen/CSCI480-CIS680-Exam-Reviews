# CSCI 480 / CIS 680 Advanced Databases

## Final Exam Review and Question List — Fall 2026

The final exam review focuses on Weeks 8–14 and excludes topics already tested on the midterm.

### Part I — Multiple Choice and True/False Review

Review these quizzes posted on Canvas:

1. [Chapter 10 Quiz — Transaction Management and Concurrency Control (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33663669). Focus on rollback and savepoints, conflicting operations, serializability, locks, and deadlocks.
2. [Chapter 11 Quiz — Database Performance Tuning and Query Optimization (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33735941). Focus on access paths, indexes, selectivity, and interpreting execution plans.
3. [Chapter 12 Quiz (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33943570). Focus on data and processing distribution, horizontal and vertical fragmentation, distribution and transaction transparency, two-phase commit, and the CAP theorem.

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

### 3. Query optimization — Indexes and access-plan costs

Consider the following query on a `Customer` table with 10,000 rows. The `membership_status` column has two possible values, and `postal_code` has many distinct values. There are 4,000 active customers in the table. There are 500 customers in postal code `'53144'`, and 200 of those customers have active memberships.

```sql
SELECT last_name, first_name, postal_code, membership_status
FROM Customer
WHERE membership_status = 'Active' AND postal_code = '53144'
ORDER BY last_name, first_name;
```

- Which filter column has lower data sparsity? Explain which filter is the better candidate for a single-column index in this query.
- Write one `CREATE INDEX` statement for the more selective filter and one for a separate composite index that matches the `ORDER BY` columns.
- Compare the two plans below. Show the number of rows passed to the sort and the total estimated cost of each plan. Which plan is cheaper under the stated assumptions?

| Plan | Steps and estimated costs |
| --- | --- |
| A — Full table scan | Read and filter all 10,000 rows at one cost unit per row. Sort the qualifying rows at one cost unit per row. |
| B — Postal-code index | Read 500 matching index entries at one cost unit per entry. Fetch and check the corresponding 500 table rows at one cost unit per row. Sort the qualifying rows at one cost unit per row. |

Use this simplified cost model for the comparison. Both plans include a sort.

**Worked solution**

`membership_status` has lower data sparsity because it has only two distinct values. The postal-code filter matches **500 of 10,000 rows (5%)**, while the active-status filter matches **4,000 of 10,000 rows (40%)**. The postal-code filter is more selective.

```sql
CREATE INDEX idx_customer_postal_code ON Customer (postal_code);

CREATE INDEX idx_customer_name ON Customer (last_name, first_name);
```

The first index supports the postal-code filter. The composite index matches the `ORDER BY` columns. The two plans in this exercise both use an explicit sort.

Both plans apply both filters before sorting, so **200 rows** reach the sort in either plan.

| Cost component | Plan A — Full table scan | Plan B — Postal-code index |
| --- | ---: | ---: |
| Read matching index entries | 0 | 500 |
| Read and filter table rows | 10,000 | 500 |
| Sort qualifying rows | 200 | 200 |
| **Total estimated cost** | **10,200** | **1,200** |

**Plan B is cheaper by 9,000 cost units** under the stated model. The index reduces the number of table rows examined from 10,000 to 500.

**Review material:** [Chapter 11 Problems 1–2 (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33735943) for data sparsity and index definitions, and [Chapter 11 Problem 3 (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33735945) for comparing a full scan with an index-based access plan. In [Week 9 lecture — Query Processing and Query Optimization (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33699622), see **Part 1, slide 20** for data sparsity and **Part 2, slides 10 and 20** for plan costs and index selectivity.

### 4. OLAP — Grouping and summaries

Given `Sales(region, category, amount)`, use PostgreSQL to compute total sales by region and category, by region alone, and across all rows. Use `ROLLUP` or `GROUPING SETS`. Explain what additional subtotal `CUBE(region, category)` would produce and how `GROUPING()` identifies subtotal rows. If the totals are stored in a materialized view, explain what must happen after new sales are loaded.

**Review material:** [Week 10 lecture — Data Warehousing and OLAP Technology (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33743104), the OLAP and Data Warehousing assignment, and the [PostgreSQL OLAP labs](https://github.com/orientchen/Advanced-Databases-OLAP).

| What Question 4 asks | Where to review |
| --- | --- |
| Produce region-and-category totals, region subtotals, and a grand total. | **Slide 28 — The ROLLUP Extension.** The lecture example shows how `ROLLUP` removes grouping columns from right to left. |
| Identify the extra subtotal from `CUBE`. | **Slides 27 and 29 — The CUBE operator and The CUBE Extension.** The examples show how `CUBE` generates all grouping combinations. |
| Use `GROUPING()` to identify subtotal rows. | **PostgreSQL OLAP lab.** Practice using `GROUPING()` to recognize subtotal rows in SQL output. |
| Explain what happens after new sales are loaded. | **Slides 30–31 — Materialized Views.** Review when stored totals need to be refreshed. |

### 5. Data mining — Frequent itemsets and association rules

Suppose four baskets contain `{bread, milk}`, `{bread, eggs}`, `{bread, milk, eggs}`, and `{milk}`. Compute the support of `{bread, milk}` and the confidence and lift of the rule `bread → milk`. Determine whether the itemset meets a 50% minimum support threshold and explain what the lift says about the rule.

**Review material:** [Week 11 lecture — Knowledge Discovery and the KDD Process (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33781158), [Week 11 lecture — Data Mining, Association Rules, and SQL (Canvas)](https://uwpks.instructure.com/courses/853742/modules/items/33781185), and the [FP-Growth practice notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Mining-Frequent-Patterns-Progressive-Student.ipynb).

### 6. Information retrieval — Ranking and effectiveness

Use raw term counts for TF and `IDF(t) = ln(N / df(t))`. A collection has 10 documents, and the term “index” appears in 2. The term occurs twice in D1 and once in D2. Compute its TF-IDF weight in each document. Then explain how cosine similarity uses the complete query and document vectors to rank documents.

A search returns 5 documents, 3 of which are relevant. There are 6 relevant documents in the collection. Compute precision and recall.

**Review material:** Week 12 **Information Retrieval** lecture and **Homework: Text Retrieval**, plus the [Term Weighting notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Text-Retrieval-Term-Weighting.ipynb) and the [Similarity and Retrieval Effectiveness notebook](https://github.com/orientchen/Advanced-Databases-Frequent-Patterns/blob/main/Text-Retrieval-Similarity-and-Effectiveness.ipynb).

| What Question 6 asks | Where to review |
| --- | --- |
| Compute TF-IDF using raw term counts. | **Term Weighting notebook, Sections 1, 3, and 4** cover raw TF, IDF, and how to combine them. |
| Explain how cosine similarity ranks documents using complete vectors. | **Similarity and Effectiveness notebook, Sections 1 and 3** cover shared vocabulary order and cosine similarity. The worked example in Section 1 ranks three documents for one query. |
| Compute precision and recall. | **Similarity and Effectiveness notebook, Section 4** gives the formulas and a worked example. **Section 5, Practice Question 3** is the closest practice problem. |

### 7. Neo4j — Cypher patterns

Assume the graph contains `(:Student)-[:ENROLLED_IN]->(:Course)`. Write a Cypher query that returns each student and the titles of their courses, including students with no enrollments. Explain how the results would change if you used a required match for the enrollment pattern.

**Review material:** Week 12 **Graph Databases and Neo4j**, the [Cypher syntax tutorial](https://github.com/orientchen/Advanced-Databases-Neo4j/blob/main/docs/cypher-syntax-tutorial.md), and [Neo4j Cypher Practice](https://github.com/orientchen/Advanced-Databases-Neo4j/blob/main/exercises/README.md).

### 8. MongoDB — Documents and queries

Assume the `orders` collection contains documents with `customerId`, `status`, and `total` fields. Write a `mongosh` query to find pending orders with totals of at least 100 and return only `customerId` and `total`, omitting `_id`. Explain one reason to embed line items within an order document and one reason to reference customer information separately.

**Review material:** Weeks 13–14 **NoSQL Databases and Big Data Storage Systems**, **Learn MongoDB with Code Examples**, and the [MongoDB hands-on lab](https://github.com/orientchen/Advanced-Databases-NoSQL-MongoDB/blob/main/exercises/lab.md).

## Preparation

Review the Chapter 10, 11, and 12 quizzes, the relevant lectures, and the post-midterm exercises and assignments. Practice solving problems independently. Show your calculations, trace query results, and explain your reasoning.
