# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

An INNER JOIN returns only rows where there is a match in both tables. A LEFT JOIN returns all rows from the left table and matches from the right table, or NULL if there is no match. I would use INNER JOIN when I only want related data from both tables. I would use LEFT JOIN when I still want to see all records from the left table even if there is no related data.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This query returns all users and the total number of bookmarks each user has. It uses LEFT JOIN, so users with zero bookmarks are still included. The COUNT(bookmarks.bookmark_id) counts only matching bookmark rows for each user. Users with no bookmarks appear because LEFT JOIN keeps all users even when there is no match.

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

The pg library is a Node.js library used to connect and run SQL queries in a PostgreSQL database. You cannot run SQL directly in a .js file because JavaScript needs a database driver to communicate with PostgreSQL. A connection pool is a group of reusable database connections. It improves performance by reusing connections instead of creating a new one every tim

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A parameterized query safely inserts values into SQL using placeholders instead of string concatenation. It prevents SQL injection attacks and makes queries more secure. The safe version is:

```js
pool.query(
  'SELECT * FROM users WHERE username = $1',
  [username]
);``` 
