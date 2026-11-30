# Azraq SQL outcomes by task

“Pass” means the SQL result matched the expected result. The per-task table compares Luna-low retrieved schema with Luna-high retrieved schema. Luna-high was tested only on the 53 examples Luna-low failed in that condition; other high-effort outcomes are “Not run.”

## Difficulty-level success rates

The benchmark does not supply difficulty labels. These approximate labels are assigned from SQL category: **Easy** = filter or date; **Medium** = aggregation or join; **Hard** = multi-table or subtype join.

| Difficulty | Luna-low retrieved (120 tasks) | Luna-low full schema (120 tasks) | Luna-high retrieved (low-failure cohort) |
|---|---:|---:|---:|
| Easy | 17/40 (42.5%) | 24/40 (60.0%) | 4/23 (17.4%) |
| Medium | 28/50 (56.0%) | 35/50 (70.0%) | 3/22 (13.6%) |
| Hard | 22/30 (73.3%) | 27/30 (90.0%) | 0/8 (0.0%) |

Luna-low overall success: retrieved **67/120 (55.8%)**; full schema **86/120 (71.7%)**. Luna-high retrieved: **7/53 (13.2%)**. High-effort rates cover only the low-failure cohort, while both low-effort columns cover all 120 tasks.

## Luna-low failure rates by SQL category

Failures are incorrect expected results or SQL failures, divided by all tasks in that category. Both contexts use the same 120 examples.

| SQL category | Tasks | Retrieved failures | Full-schema failures |
|---|---:|---:|---:|
| aggregation | 30 | 15/30 (50.0%) | 10/30 (33.3%) |
| date | 15 | 11/15 (73.3%) | 10/15 (66.7%) |
| filter | 25 | 12/25 (48.0%) | 6/25 (24.0%) |
| join | 20 | 7/20 (35.0%) | 5/20 (25.0%) |
| multi_table | 10 | 8/10 (80.0%) | 3/10 (30.0%) |
| subtype_join | 20 | 0/20 (0.0%) | 0/20 (0.0%) |

Date queries have the highest Luna-low failure rate in both contexts: 73.3% with retrieved schema and 66.7% with full schema. Filtering also has a high retrieved-schema failure rate (48.0%), which drops to 24.0% with full schema. These rates show where failures cluster; they do not by themselves establish the cause.

## Every task

| ID | Category | Difficulty | Luna-low retrieved | Luna-high retrieved |
|---|---|---|---|---|
| eval-001 | filter | Easy | Pass | Not run |
| eval-002 | filter | Easy | Pass | Not run |
| eval-003 | filter | Easy | Pass | Not run |
| eval-004 | filter | Easy | Pass | Not run |
| eval-005 | filter | Easy | Pass | Not run |
| eval-006 | filter | Easy | Pass | Not run |
| eval-007 | filter | Easy | Pass | Not run |
| eval-008 | filter | Easy | Pass | Not run |
| eval-009 | filter | Easy | Pass | Not run |
| eval-010 | filter | Easy | Pass | Not run |
| eval-011 | filter | Easy | Fail | Pass |
| eval-012 | filter | Easy | Pass | Not run |
| eval-013 | filter | Easy | Pass | Not run |
| eval-014 | filter | Easy | Fail | Pass |
| eval-015 | filter | Easy | Fail | Pass |
| eval-016 | filter | Easy | Fail | Fail |
| eval-017 | filter | Easy | Fail | Fail |
| eval-018 | filter | Easy | Fail | Fail |
| eval-019 | filter | Easy | Fail | Fail |
| eval-020 | filter | Easy | Fail | Fail |
| eval-021 | filter | Easy | Pass | Not run |
| eval-022 | filter | Easy | Fail | Fail |
| eval-023 | filter | Easy | Fail | Fail |
| eval-024 | filter | Easy | Fail | Fail |
| eval-025 | filter | Easy | Fail | Fail |
| eval-026 | date | Easy | Fail | Fail |
| eval-027 | date | Easy | Fail | Fail |
| eval-028 | date | Easy | Fail | Fail |
| eval-029 | date | Easy | Fail | Fail |
| eval-030 | date | Easy | Fail | Fail |
| eval-031 | date | Easy | Fail | Fail |
| eval-032 | date | Easy | Fail | Fail |
| eval-033 | date | Easy | Fail | Fail |
| eval-034 | date | Easy | Fail | Fail |
| eval-035 | date | Easy | Fail | Fail |
| eval-036 | date | Easy | Pass | Not run |
| eval-037 | date | Easy | Pass | Not run |
| eval-038 | date | Easy | Fail | Pass |
| eval-039 | date | Easy | Pass | Not run |
| eval-040 | date | Easy | Pass | Not run |
| eval-041 | aggregation | Medium | Pass | Not run |
| eval-042 | aggregation | Medium | Pass | Not run |
| eval-043 | aggregation | Medium | Pass | Not run |
| eval-044 | aggregation | Medium | Pass | Not run |
| eval-045 | aggregation | Medium | Pass | Not run |
| eval-046 | aggregation | Medium | Pass | Not run |
| eval-047 | aggregation | Medium | Pass | Not run |
| eval-048 | aggregation | Medium | Pass | Not run |
| eval-049 | aggregation | Medium | Pass | Not run |
| eval-050 | aggregation | Medium | Pass | Not run |
| eval-051 | aggregation | Medium | Fail | Fail |
| eval-052 | aggregation | Medium | Fail | Fail |
| eval-053 | aggregation | Medium | Fail | Fail |
| eval-054 | aggregation | Medium | Fail | Fail |
| eval-055 | aggregation | Medium | Fail | Fail |
| eval-056 | aggregation | Medium | Fail | Fail |
| eval-057 | aggregation | Medium | Fail | Fail |
| eval-058 | aggregation | Medium | Fail | Fail |
| eval-059 | aggregation | Medium | Fail | Fail |
| eval-060 | aggregation | Medium | Fail | Fail |
| eval-061 | aggregation | Medium | Pass | Not run |
| eval-062 | aggregation | Medium | Pass | Not run |
| eval-063 | aggregation | Medium | Pass | Not run |
| eval-064 | aggregation | Medium | Pass | Not run |
| eval-065 | aggregation | Medium | Pass | Not run |
| eval-066 | aggregation | Medium | Fail | Pass |
| eval-067 | aggregation | Medium | Fail | Fail |
| eval-068 | aggregation | Medium | Fail | Fail |
| eval-069 | aggregation | Medium | Fail | Fail |
| eval-070 | aggregation | Medium | Fail | Fail |
| eval-071 | join | Medium | Pass | Not run |
| eval-072 | join | Medium | Pass | Not run |
| eval-073 | join | Medium | Pass | Not run |
| eval-074 | join | Medium | Pass | Not run |
| eval-075 | join | Medium | Pass | Not run |
| eval-076 | join | Medium | Pass | Not run |
| eval-077 | join | Medium | Pass | Not run |
| eval-078 | join | Medium | Fail | Pass |
| eval-079 | join | Medium | Pass | Not run |
| eval-080 | join | Medium | Fail | Pass |
| eval-081 | join | Medium | Fail | Fail |
| eval-082 | join | Medium | Fail | Fail |
| eval-083 | join | Medium | Fail | Fail |
| eval-084 | join | Medium | Fail | Fail |
| eval-085 | join | Medium | Fail | Fail |
| eval-086 | join | Medium | Pass | Not run |
| eval-087 | join | Medium | Pass | Not run |
| eval-088 | join | Medium | Pass | Not run |
| eval-089 | join | Medium | Pass | Not run |
| eval-090 | join | Medium | Pass | Not run |
| eval-091 | subtype_join | Hard | Pass | Not run |
| eval-092 | subtype_join | Hard | Pass | Not run |
| eval-093 | subtype_join | Hard | Pass | Not run |
| eval-094 | subtype_join | Hard | Pass | Not run |
| eval-095 | subtype_join | Hard | Pass | Not run |
| eval-096 | subtype_join | Hard | Pass | Not run |
| eval-097 | subtype_join | Hard | Pass | Not run |
| eval-098 | subtype_join | Hard | Pass | Not run |
| eval-099 | subtype_join | Hard | Pass | Not run |
| eval-100 | subtype_join | Hard | Pass | Not run |
| eval-101 | subtype_join | Hard | Pass | Not run |
| eval-102 | subtype_join | Hard | Pass | Not run |
| eval-103 | subtype_join | Hard | Pass | Not run |
| eval-104 | subtype_join | Hard | Pass | Not run |
| eval-105 | subtype_join | Hard | Pass | Not run |
| eval-106 | subtype_join | Hard | Pass | Not run |
| eval-107 | subtype_join | Hard | Pass | Not run |
| eval-108 | subtype_join | Hard | Pass | Not run |
| eval-109 | subtype_join | Hard | Pass | Not run |
| eval-110 | subtype_join | Hard | Pass | Not run |
| eval-111 | multi_table | Hard | Pass | Not run |
| eval-112 | multi_table | Hard | Fail | Fail |
| eval-113 | multi_table | Hard | Pass | Not run |
| eval-114 | multi_table | Hard | Fail | Fail |
| eval-115 | multi_table | Hard | Fail | Fail |
| eval-116 | multi_table | Hard | Fail | Fail |
| eval-117 | multi_table | Hard | Fail | Fail |
| eval-118 | multi_table | Hard | Fail | Fail |
| eval-119 | multi_table | Hard | Fail | Fail |
| eval-120 | multi_table | Hard | Fail | Fail |

## Full-schema Luna-low failures: generated SQL and ground truth

This section contains all 34 full-schema Luna-low failures, grouped by SQL category. “Generated SQL” is the model’s saved output; “Ground truth” is the benchmark reference SQL and expected result. The original Luna-low artifact stores generated SQL and pass/fail status, but not the actual rows returned by each failed query, so those rows are not reproduced here.

### aggregation (10 failures)

#### eval-051 — How many repayment counts by year are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
  EXTRACT(YEAR FROM payment_date)::INTEGER AS year,
  COUNT(*) AS repayment_count
FROM repayments
GROUP BY EXTRACT(YEAR FROM payment_date)
ORDER BY year
```

**Ground truth SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

**Expected result:**

```json
[["2020-01-01", 640501], ["2021-01-01", 3886317], ["2022-01-01", 7146905], ["2023-01-01", 10315594], ["2024-01-01", 13396197], ["2025-01-01", 6624221]]
```

#### eval-052 — Count the repayment counts by year in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT EXTRACT(YEAR FROM payment_date)::INTEGER AS year,
       COUNT(*) AS repayment_count
FROM repayments
GROUP BY EXTRACT(YEAR FROM payment_date)
ORDER BY year
```

**Ground truth SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

**Expected result:**

```json
[["2020-01-01", 640501], ["2021-01-01", 3886317], ["2022-01-01", 7146905], ["2023-01-01", 10315594], ["2024-01-01", 13396197], ["2025-01-01", 6624221]]
```

#### eval-053 — What is the total number of repayment counts by year?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    EXTRACT(YEAR FROM payment_date)::INTEGER AS year,
    COUNT(*) AS repayment_count
FROM repayments
GROUP BY EXTRACT(YEAR FROM payment_date)
ORDER BY year
```

**Ground truth SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

**Expected result:**

```json
[["2020-01-01", 640501], ["2021-01-01", 3886317], ["2022-01-01", 7146905], ["2023-01-01", 10315594], ["2024-01-01", 13396197], ["2025-01-01", 6624221]]
```

#### eval-054 — Show me the count of repayment counts by year.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    EXTRACT(YEAR FROM payment_date)::INTEGER AS year,
    COUNT(*) AS repayment_count
FROM repayments
GROUP BY EXTRACT(YEAR FROM payment_date)
ORDER BY year
```

**Ground truth SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

**Expected result:**

```json
[["2020-01-01", 640501], ["2021-01-01", 3886317], ["2022-01-01", 7146905], ["2023-01-01", 10315594], ["2024-01-01", 13396197], ["2025-01-01", 6624221]]
```

#### eval-055 — Give the number of repayment counts by year.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    EXTRACT(YEAR FROM payment_date)::integer AS year,
    COUNT(*) AS repayment_count
FROM repayments
GROUP BY EXTRACT(YEAR FROM payment_date)
ORDER BY year
```

**Ground truth SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

**Expected result:**

```json
[["2020-01-01", 640501], ["2021-01-01", 3886317], ["2022-01-01", 7146905], ["2023-01-01", 10315594], ["2024-01-01", 13396197], ["2025-01-01", 6624221]]
```

#### eval-056 — How many savings account counts and average balances by status are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    status,
    COUNT(*) AS savings_account_count,
    AVG(balance) AS average_balance
FROM savings_accounts
GROUP BY status
ORDER BY status
```

**Ground truth SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

**Expected result:**

```json
[["Active", 2208300, "86421.43"], ["Closed", 138315, "87175.81"], ["Dormant", 413385, "86318.68"]]
```

#### eval-057 — Count the savings account counts and average balances by status in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    status,
    COUNT(*) AS savings_account_count,
    AVG(balance) AS average_balance
FROM savings_accounts
GROUP BY status
ORDER BY status
```

**Ground truth SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

**Expected result:**

```json
[["Active", 2208300, "86421.43"], ["Closed", 138315, "87175.81"], ["Dormant", 413385, "86318.68"]]
```

#### eval-058 — What is the total number of savings account counts and average balances by status?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    status,
    COUNT(*) AS savings_account_count,
    AVG(balance) AS average_balance
FROM savings_accounts
GROUP BY status
ORDER BY status
```

**Ground truth SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

**Expected result:**

```json
[["Active", 2208300, "86421.43"], ["Closed", 138315, "87175.81"], ["Dormant", 413385, "86318.68"]]
```

#### eval-059 — Show me the count of savings account counts and average balances by status.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    status,
    COUNT(*) AS savings_account_count,
    AVG(balance) AS average_balance
FROM savings_accounts
GROUP BY status
ORDER BY status
```

**Ground truth SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

**Expected result:**

```json
[["Active", 2208300, "86421.43"], ["Closed", 138315, "87175.81"], ["Dormant", 413385, "86318.68"]]
```

#### eval-060 — Give the number of savings account counts and average balances by status.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    status,
    COUNT(*) AS savings_account_count,
    AVG(balance) AS average_balance
FROM savings_accounts
GROUP BY status
ORDER BY status
```

**Ground truth SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

**Expected result:**

```json
[["Active", 2208300, "86421.43"], ["Closed", 138315, "87175.81"], ["Dormant", 413385, "86318.68"]]
```

### date (10 failures)

#### eval-026 — How many loan disbursement date range are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS loan_count,
    MIN(disbursed_date) AS earliest_disbursement_date,
    MAX(disbursed_date) AS latest_disbursement_date
FROM loans
WHERE disbursed_date IS NOT NULL
```

**Ground truth SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

**Expected result:**

```json
[["2020-06-09", "2025-06-09"]]
```

#### eval-027 — Count the loan disbursement date range in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS loan_count,
    MIN(disbursed_date) AS earliest_disbursement_date,
    MAX(disbursed_date) AS latest_disbursement_date
FROM loans
```

**Ground truth SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

**Expected result:**

```json
[["2020-06-09", "2025-06-09"]]
```

#### eval-028 — What is the total number of loan disbursement date range?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS total_loans,
    MIN(disbursed_date) AS earliest_disbursement_date,
    MAX(disbursed_date) AS latest_disbursement_date
FROM loans
WHERE disbursed_date IS NOT NULL
```

**Ground truth SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

**Expected result:**

```json
[["2020-06-09", "2025-06-09"]]
```

#### eval-029 — Show me the count of loan disbursement date range.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS loan_count,
    MIN(disbursed_date) AS earliest_disbursement_date,
    MAX(disbursed_date) AS latest_disbursement_date
FROM loans
```

**Ground truth SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

**Expected result:**

```json
[["2020-06-09", "2025-06-09"]]
```

#### eval-030 — Give the number of loan disbursement date range.

Failure: `invalid_sql`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    disbursed_date,
    COUNT(*) AS loan_count
FROM loans
GROUP BY disbursed_date
ORDER BY disbursed_date
```

**Ground truth SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

**Expected result:**

```json
[["2020-06-09", "2025-06-09"]]
```

#### eval-031 — How many repayment date range are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS repayment_count,
    MIN(payment_date) AS earliest_payment_date,
    MAX(payment_date) AS latest_payment_date
FROM repayments
```

**Ground truth SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

**Expected result:**

```json
[["2020-06-09", "2025-06-10"]]
```

#### eval-032 — Count the repayment date range in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS repayment_count,
    MIN(payment_date) AS earliest_repayment_date,
    MAX(payment_date) AS latest_repayment_date
FROM repayments
```

**Ground truth SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

**Expected result:**

```json
[["2020-06-09", "2025-06-10"]]
```

#### eval-033 — What is the total number of repayment date range?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS total_repayments,
    MIN(payment_date) AS earliest_repayment_date,
    MAX(payment_date) AS latest_repayment_date
FROM repayments
```

**Ground truth SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

**Expected result:**

```json
[["2020-06-09", "2025-06-10"]]
```

#### eval-034 — Show me the count of repayment date range.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS repayment_count,
    MIN(payment_date) AS earliest_payment_date,
    MAX(payment_date) AS latest_payment_date
FROM repayments
```

**Ground truth SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

**Expected result:**

```json
[["2020-06-09", "2025-06-10"]]
```

#### eval-035 — Give the number of repayment date range.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    COUNT(*) AS repayment_count,
    MIN(payment_date) AS earliest_payment_date,
    MAX(payment_date) AS latest_payment_date
FROM repayments
```

**Ground truth SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

**Expected result:**

```json
[["2020-06-09", "2025-06-10"]]
```

### filter (6 failures)

#### eval-016 — How many active loans are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS active_loan_count
FROM loans
WHERE LOWER(status) = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

**Expected result:**

```json
[[0]]
```

#### eval-018 — What is the total number of active loans?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS total_active_loans
FROM loans
WHERE LOWER(status) = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

**Expected result:**

```json
[[0]]
```

#### eval-019 — Show me the count of active loans.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS active_loan_count
FROM loans
WHERE LOWER(status) = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

**Expected result:**

```json
[[0]]
```

#### eval-022 — Count the active savings accounts in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS active_savings_account_count
FROM savings_accounts
WHERE status = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

**Expected result:**

```json
[[2208300]]
```

#### eval-024 — Show me the count of active savings accounts.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS active_savings_account_count
FROM savings_accounts
WHERE status = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

**Expected result:**

```json
[[2208300]]
```

#### eval-025 — Give the number of active savings accounts.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT COUNT(*) AS active_savings_account_count
FROM savings_accounts
WHERE status = 'active'
```

**Ground truth SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

**Expected result:**

```json
[[2208300]]
```

### join (5 failures)

#### eval-081 — How many client counts by branch are there?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    b.id AS branch_id,
    b.name AS branch_name,
    COUNT(c.id) AS client_count
FROM branches AS b
LEFT JOIN clients AS c
    ON c.branch_id = b.id
GROUP BY b.id, b.name
ORDER BY b.name
```

**Ground truth SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

**Expected result:**

```json
[["Azraq Bank – Abu Dhabi Main Branch, Blue Tower, Khalifa St., Corniche Road, Abu Dhabi", 332688], ["Azraq Bank – Ajman Main Branch, near Ajman Gold Souq, Ajman", 332896], ["Azraq Bank – Al Ain Main Branch, Al Ain Mall area, Al Ain", 333532], ["Azraq Bank – Al Aweer Express Banking, Ras Al Khor, Dubai", 332265], ["Azraq Bank – Al Nakheel Express Banking, Ras Al Khaimah", 333762], ["Azraq Bank – Burjuman Branch, Bur Dubai (Near Burjuman Metro)", 332814], ["Azraq Bank – Dubai Internet City Branch, Sheikh Zayed Road, Dubai", 333725], ["Azraq Bank – Ghusais Branch, Amman Street, Dubai", 333105], ["Azraq Bank – Muraqqabat Branch, Abu Bakr Al Siddique Road, Dubai", 334467], ["Azraq Bank – Mussaffah Branch, Musaffah Industrial Area, Abu Dhabi", 334123], ["Azraq Bank – Sharjah Industrial Area Branch, Industrial Area No. 11, Sharjah", 332826], ["Azraq Bank – Sheikh Zayed Road Branch (Al Hawai Tower), DIFC, Dubai", 333797]]
```

#### eval-082 — Count the client counts by branch in the dataset.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    b.id AS branch_id,
    b.name AS branch_name,
    COUNT(c.id) AS client_count
FROM branches AS b
LEFT JOIN clients AS c
    ON c.branch_id = b.id
GROUP BY b.id, b.name
ORDER BY b.id
```

**Ground truth SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

**Expected result:**

```json
[["Azraq Bank – Abu Dhabi Main Branch, Blue Tower, Khalifa St., Corniche Road, Abu Dhabi", 332688], ["Azraq Bank – Ajman Main Branch, near Ajman Gold Souq, Ajman", 332896], ["Azraq Bank – Al Ain Main Branch, Al Ain Mall area, Al Ain", 333532], ["Azraq Bank – Al Aweer Express Banking, Ras Al Khor, Dubai", 332265], ["Azraq Bank – Al Nakheel Express Banking, Ras Al Khaimah", 333762], ["Azraq Bank – Burjuman Branch, Bur Dubai (Near Burjuman Metro)", 332814], ["Azraq Bank – Dubai Internet City Branch, Sheikh Zayed Road, Dubai", 333725], ["Azraq Bank – Ghusais Branch, Amman Street, Dubai", 333105], ["Azraq Bank – Muraqqabat Branch, Abu Bakr Al Siddique Road, Dubai", 334467], ["Azraq Bank – Mussaffah Branch, Musaffah Industrial Area, Abu Dhabi", 334123], ["Azraq Bank – Sharjah Industrial Area Branch, Industrial Area No. 11, Sharjah", 332826], ["Azraq Bank – Sheikh Zayed Road Branch (Al Hawai Tower), DIFC, Dubai", 333797]]
```

#### eval-083 — What is the total number of client counts by branch?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    b.id AS branch_id,
    b.name AS branch_name,
    COUNT(c.id) AS client_count
FROM branches AS b
LEFT JOIN clients AS c
    ON c.branch_id = b.id
GROUP BY b.id, b.name
ORDER BY b.name
```

**Ground truth SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

**Expected result:**

```json
[["Azraq Bank – Abu Dhabi Main Branch, Blue Tower, Khalifa St., Corniche Road, Abu Dhabi", 332688], ["Azraq Bank – Ajman Main Branch, near Ajman Gold Souq, Ajman", 332896], ["Azraq Bank – Al Ain Main Branch, Al Ain Mall area, Al Ain", 333532], ["Azraq Bank – Al Aweer Express Banking, Ras Al Khor, Dubai", 332265], ["Azraq Bank – Al Nakheel Express Banking, Ras Al Khaimah", 333762], ["Azraq Bank – Burjuman Branch, Bur Dubai (Near Burjuman Metro)", 332814], ["Azraq Bank – Dubai Internet City Branch, Sheikh Zayed Road, Dubai", 333725], ["Azraq Bank – Ghusais Branch, Amman Street, Dubai", 333105], ["Azraq Bank – Muraqqabat Branch, Abu Bakr Al Siddique Road, Dubai", 334467], ["Azraq Bank – Mussaffah Branch, Musaffah Industrial Area, Abu Dhabi", 334123], ["Azraq Bank – Sharjah Industrial Area Branch, Industrial Area No. 11, Sharjah", 332826], ["Azraq Bank – Sheikh Zayed Road Branch (Al Hawai Tower), DIFC, Dubai", 333797]]
```

#### eval-084 — Show me the count of client counts by branch.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    b.id AS branch_id,
    b.name AS branch_name,
    COUNT(c.id) AS client_count
FROM branches AS b
LEFT JOIN clients AS c
    ON c.branch_id = b.id
GROUP BY b.id, b.name
ORDER BY b.name
```

**Ground truth SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

**Expected result:**

```json
[["Azraq Bank – Abu Dhabi Main Branch, Blue Tower, Khalifa St., Corniche Road, Abu Dhabi", 332688], ["Azraq Bank – Ajman Main Branch, near Ajman Gold Souq, Ajman", 332896], ["Azraq Bank – Al Ain Main Branch, Al Ain Mall area, Al Ain", 333532], ["Azraq Bank – Al Aweer Express Banking, Ras Al Khor, Dubai", 332265], ["Azraq Bank – Al Nakheel Express Banking, Ras Al Khaimah", 333762], ["Azraq Bank – Burjuman Branch, Bur Dubai (Near Burjuman Metro)", 332814], ["Azraq Bank – Dubai Internet City Branch, Sheikh Zayed Road, Dubai", 333725], ["Azraq Bank – Ghusais Branch, Amman Street, Dubai", 333105], ["Azraq Bank – Muraqqabat Branch, Abu Bakr Al Siddique Road, Dubai", 334467], ["Azraq Bank – Mussaffah Branch, Musaffah Industrial Area, Abu Dhabi", 334123], ["Azraq Bank – Sharjah Industrial Area Branch, Industrial Area No. 11, Sharjah", 332826], ["Azraq Bank – Sheikh Zayed Road Branch (Al Hawai Tower), DIFC, Dubai", 333797]]
```

#### eval-085 — Give the number of client counts by branch.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    b.id AS branch_id,
    b.name AS branch_name,
    COUNT(c.id) AS client_count
FROM branches AS b
LEFT JOIN clients AS c
    ON c.branch_id = b.id
GROUP BY b.id, b.name
ORDER BY b.name
```

**Ground truth SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

**Expected result:**

```json
[["Azraq Bank – Abu Dhabi Main Branch, Blue Tower, Khalifa St., Corniche Road, Abu Dhabi", 332688], ["Azraq Bank – Ajman Main Branch, near Ajman Gold Souq, Ajman", 332896], ["Azraq Bank – Al Ain Main Branch, Al Ain Mall area, Al Ain", 333532], ["Azraq Bank – Al Aweer Express Banking, Ras Al Khor, Dubai", 332265], ["Azraq Bank – Al Nakheel Express Banking, Ras Al Khaimah", 333762], ["Azraq Bank – Burjuman Branch, Bur Dubai (Near Burjuman Metro)", 332814], ["Azraq Bank – Dubai Internet City Branch, Sheikh Zayed Road, Dubai", 333725], ["Azraq Bank – Ghusais Branch, Amman Street, Dubai", 333105], ["Azraq Bank – Muraqqabat Branch, Abu Bakr Al Siddique Road, Dubai", 334467], ["Azraq Bank – Mussaffah Branch, Musaffah Industrial Area, Abu Dhabi", 334123], ["Azraq Bank – Sharjah Industrial Area Branch, Industrial Area No. 11, Sharjah", 332826], ["Azraq Bank – Sheikh Zayed Road Branch (Al Hawai Tower), DIFC, Dubai", 333797]]
```

### multi_table (3 failures)

#### eval-114 — Show me the count of loan counts by product with a funding line.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    lp.name AS product_name,
    fl.name AS funding_line_name,
    COUNT(l.id) AS loan_count
FROM loans AS l
JOIN loan_products AS lp
    ON l.product_id = lp.id
JOIN funding_lines AS fl
    ON lp.funding_line_id = fl.id
GROUP BY lp.id, lp.name, fl.id, fl.name
ORDER BY lp.name, fl.name
```

**Ground truth SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

**Expected result:**

```json
[["Agriculture Loan", 17905], ["Asset-Based Lending", 17907], ["Auto Loan", 89519], ["Auto Loan Refinance", 89996], ["Bank Guarantee", 17692], ["Bridge Loan", 17678], ["Business Line of Credit (Secured)", 17838], ["Business Line of Credit (Unsecured)", 17690], ["Cheque Discounting", 17819], ["Commercial Real Estate Loan", 17908], ["Construction Loan", 17950], ["Debt Consolidation Loan", 89944], ["Equipment Financing", 17456], ["Escrow Agent Financing", 17730], ["Home Equity Line of Credit (HELOC)", 89750], ["Home Equity Loan", 90297], ["Home Mortgage (Adjustable)", 89720], ["Home Mortgage (Fixed)", 89701], ["Invoice Discounting", 17711], ["Lease Financing (Ijarah)", 17743], ["Merchant Finance Facility", 17552], ["Personal Loan", 90455], ["Post-shipment Finance", 17831], ["Pre-shipment Finance", 17655], ["Receivables Factoring", 17785], ["Refinancing Facility", 17692], ["SBA-Backed Business Loan", 17808], ["Secured Personal Loan", 89601], ["Small Business Loan", 18045], ["Standby Letter of Credit", 17520], ["Structured Trade Finance", 17860], ["Student Loan", 89908], ["Student Loan (Private)", 89668], ["Syndicated Loan", 17756], ["Term Loan Commercial", 17763], ["Unsecured Personal Loan", 89532], ["Warehouse Line of Credit", 17682], ["Working Capital Overdraft", 17933]]
```

#### eval-118 — What is the total number of clients by district through their city?

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    d.id AS district_id,
    d.name AS district_name,
    COUNT(c.id) AS client_count
FROM districts AS d
LEFT JOIN cities AS city
    ON city.district_id = d.id
LEFT JOIN clients AS c
    ON c.city_id = city.id
GROUP BY d.id, d.name
ORDER BY d.name
```

**Ground truth SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

**Expected result:**

```json
[["Abu Dhabi", 364503], ["Ajman", 363780], ["Al Ain", 363915], ["Alexandria", 363808], ["Cairo", 363546], ["Doha", 363824], ["Dubai", 363592], ["Giza", 363526], ["Mumbai", 363259], ["Ras Al Khaimah", 363201], ["Sharjah", 363046]]
```

#### eval-120 — Give the number of clients by district through their city.

Failure: `result_mismatch`

**Generated SQL (Luna-low, full schema):**

```sql
SELECT
    d.id AS district_id,
    d.name AS district_name,
    COUNT(c.id) AS client_count
FROM districts AS d
LEFT JOIN cities AS city
    ON city.district_id = d.id
LEFT JOIN clients AS c
    ON c.city_id = city.id
GROUP BY d.id, d.name
ORDER BY d.name
```

**Ground truth SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

**Expected result:**

```json
[["Abu Dhabi", 364503], ["Ajman", 363780], ["Al Ain", 363915], ["Alexandria", 363808], ["Cairo", 363546], ["Doha", 363824], ["Dubai", 363592], ["Giza", 363526], ["Mumbai", 363259], ["Ras Al Khaimah", 363201], ["Sharjah", 363046]]
```
