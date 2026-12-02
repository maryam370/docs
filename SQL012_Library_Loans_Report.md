# SQL012 - Library Loans Report

## Scenario

A public library in Bahrain wants to review how its books are being borrowed and how much it collects in late fees.

Every loan is recorded with the book that was borrowed and the number of days the borrower kept it before returning it. A book can be kept for **14 days** without a fee. After that, the borrower pays a late fee.

The library wants a **book report** that shows how often each book is borrowed, how many loans were late, how much the book earned in late fees, and how it ranks against the other books by late fees.

---

## Table: `books`

### Schema

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| book_id | INT | Unique book identifier |
| title | VARCHAR(30) | Title of the book |
| genre | VARCHAR(10) | Genre of the book |

### Data

| book_id | title | genre |
|---------|------------------|----------|
| 1 | Mistborn | Fantasy |
| 2 | The Way of Kings | Fantasy |
| 3 | Warbreaker | Fantasy |
| 4 | Dune | Sci-Fi |
| 5 | Emma | Classic |
| 6 | Gone Girl | Thriller |

---

## Table: `loans`

### Schema

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| loan_id | INT | Unique loan identifier |
| book_id | INT | Book that was borrowed (references `books.book_id`) |
| days_kept | INT | Number of days the book was kept before being returned |

### Data

| loan_id | book_id | days_kept |
|---------|---------|-----------|
| 1 | 1 | 10 |
| 2 | 2 | 20 |
| 3 | 4 | 21 |
| 4 | 1 | 16 |
| 5 | 3 | 8 |
| 6 | 2 | 12 |
| 7 | 5 | 14 |
| 8 | 1 | 25 |
| 9 | 4 | 9 |
| 10 | 3 | 15 |
| 11 | 2 | 30 |
| 12 | 4 | 13 |
| 13 | 1 | 14 |

---

## Task

Write a SQL query that returns **one row per book** with the following columns.

**Late fee for one loan** (in BHD):

| Days kept | Fee |
|-----------|-----|
| 14 or fewer | 0 |
| 15 to 21 | 1 for each day after day 14 |
| 22 or more | 7 for the first week late, plus 2 for each day after day 21 |

For example, a loan kept for 25 days costs 7 + (25 - 21) x 2 = 15.

---

### 1. `times_borrowed`

The number of times the book was borrowed.

---

### 2. `late_loans`

The number of loans of the book that had a late fee (more than 14 days).

---

### 3. `total_fees`

The total late fees earned by the book, in BHD.

---

### 4. `fee_rank`

The book's rank by `total_fees`, highest first.

- The book with the highest `total_fees` has rank 1.
- Books with the same `total_fees` share the same rank, and the next rank is skipped. For example, two books tied for 2nd are both rank 2, and the next book is rank 4.
- Books that earned no fees are ranked too.

---

## Notes

- Return book titles, not IDs.
- Each book should appear exactly once, including books that were never borrowed.
- A book that was never borrowed has `times_borrowed`, `late_loans` and `total_fees` of 0, not NULL.

---

## Output

Return the following columns:

| Column Name |
|-------------|
| title |
| genre |
| times_borrowed |
| late_loans |
| total_fees |
| fee_rank |

---

## Sorting

Sort the final result by:
total_fees from highest to lowest, then times_borrowed from highest to lowest, then title.


## TEST CASE

```sql
CREATE TABLE books (
    book_id INT PRIMARY KEY,
    title   VARCHAR(30),
    genre   VARCHAR(10)
);

CREATE TABLE loans (
    loan_id   INT PRIMARY KEY,
    book_id   INT REFERENCES books(book_id),
    days_kept INT              -- number of days the book was kept before being returned
);

INSERT INTO books VALUES
(1, 'Mistborn', 'Fantasy'),
(2, 'The Way of Kings', 'Fantasy'),
(3, 'Warbreaker', 'Fantasy'),
(4, 'Dune', 'Sci-Fi'),
(5, 'Emma', 'Classic'),
(6, 'Gone Girl', 'Thriller');

INSERT INTO loans VALUES
(1, 1, 10),
(2, 2, 20),
(3, 4, 21),
(4, 1, 16),
(5, 3, 8),
(6, 2, 12),
(7, 5, 14),
(8, 1, 25),
(9, 4, 9),
(10, 3, 15),
(11, 2, 30),
(12, 4, 13),
(13, 1, 14);
```


## Expected Output

```text
The Way of Kings|Fantasy|3|2|31|1
Mistborn|Fantasy|4|2|17|2
Dune|Sci-Fi|3|1|7|3
Warbreaker|Fantasy|2|1|1|4
Emma|Classic|1|0|0|5
Gone Girl|Thriller|0|0|0|5
```
