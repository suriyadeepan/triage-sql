# Azraq labelled SQL examples

This document contains all 120 supported, executed examples from `data/evaluation/azraq-retrieval-labels.jsonl`. Each entry includes its question, category/pattern labels, relevant schema labels, execution status, and reference SQL. Dataset snapshot: `ba058d581b04d1d75f63ac0a4705d98ea0d8ea54dcf577ee90b58222d082dddc`.

The reference SQL is benchmark ground truth. Use the repository validation and read-only execution pipeline before running modified queries.

## Contents

1. [eval-001 — filter / clients](#eval-001)
2. [eval-002 — filter / clients](#eval-002)
3. [eval-003 — filter / clients](#eval-003)
4. [eval-004 — filter / clients](#eval-004)
5. [eval-005 — filter / clients](#eval-005)
6. [eval-006 — filter / clients](#eval-006)
7. [eval-007 — filter / clients](#eval-007)
8. [eval-008 — filter / clients](#eval-008)
9. [eval-009 — filter / clients](#eval-009)
10. [eval-010 — filter / clients](#eval-010)
11. [eval-011 — filter / clients](#eval-011)
12. [eval-012 — filter / clients](#eval-012)
13. [eval-013 — filter / clients](#eval-013)
14. [eval-014 — filter / clients](#eval-014)
15. [eval-015 — filter / clients](#eval-015)
16. [eval-016 — filter / loans](#eval-016)
17. [eval-017 — filter / loans](#eval-017)
18. [eval-018 — filter / loans](#eval-018)
19. [eval-019 — filter / loans](#eval-019)
20. [eval-020 — filter / loans](#eval-020)
21. [eval-021 — filter / savings_accounts](#eval-021)
22. [eval-022 — filter / savings_accounts](#eval-022)
23. [eval-023 — filter / savings_accounts](#eval-023)
24. [eval-024 — filter / savings_accounts](#eval-024)
25. [eval-025 — filter / savings_accounts](#eval-025)
26. [eval-026 — date / loans](#eval-026)
27. [eval-027 — date / loans](#eval-027)
28. [eval-028 — date / loans](#eval-028)
29. [eval-029 — date / loans](#eval-029)
30. [eval-030 — date / loans](#eval-030)
31. [eval-031 — date / repayments](#eval-031)
32. [eval-032 — date / repayments](#eval-032)
33. [eval-033 — date / repayments](#eval-033)
34. [eval-034 — date / repayments](#eval-034)
35. [eval-035 — date / repayments](#eval-035)
36. [eval-036 — date / clients](#eval-036)
37. [eval-037 — date / clients](#eval-037)
38. [eval-038 — date / clients](#eval-038)
39. [eval-039 — date / clients](#eval-039)
40. [eval-040 — date / clients](#eval-040)
41. [eval-041 — aggregation / loans](#eval-041)
42. [eval-042 — aggregation / loans](#eval-042)
43. [eval-043 — aggregation / loans](#eval-043)
44. [eval-044 — aggregation / loans](#eval-044)
45. [eval-045 — aggregation / loans](#eval-045)
46. [eval-046 — aggregation / clients](#eval-046)
47. [eval-047 — aggregation / clients](#eval-047)
48. [eval-048 — aggregation / clients](#eval-048)
49. [eval-049 — aggregation / clients](#eval-049)
50. [eval-050 — aggregation / clients](#eval-050)
51. [eval-051 — aggregation / repayments](#eval-051)
52. [eval-052 — aggregation / repayments](#eval-052)
53. [eval-053 — aggregation / repayments](#eval-053)
54. [eval-054 — aggregation / repayments](#eval-054)
55. [eval-055 — aggregation / repayments](#eval-055)
56. [eval-056 — aggregation / savings_accounts](#eval-056)
57. [eval-057 — aggregation / savings_accounts](#eval-057)
58. [eval-058 — aggregation / savings_accounts](#eval-058)
59. [eval-059 — aggregation / savings_accounts](#eval-059)
60. [eval-060 — aggregation / savings_accounts](#eval-060)
61. [eval-061 — aggregation / loan_products](#eval-061)
62. [eval-062 — aggregation / loan_products](#eval-062)
63. [eval-063 — aggregation / loan_products](#eval-063)
64. [eval-064 — aggregation / loan_products](#eval-064)
65. [eval-065 — aggregation / loan_products](#eval-065)
66. [eval-066 — aggregation / savings_products](#eval-066)
67. [eval-067 — aggregation / savings_products](#eval-067)
68. [eval-068 — aggregation / savings_products](#eval-068)
69. [eval-069 — aggregation / savings_products](#eval-069)
70. [eval-070 — aggregation / savings_products](#eval-070)
71. [eval-071 — join / loans](#eval-071)
72. [eval-072 — join / loans](#eval-072)
73. [eval-073 — join / loans](#eval-073)
74. [eval-074 — join / loans](#eval-074)
75. [eval-075 — join / loans](#eval-075)
76. [eval-076 — join / loans](#eval-076)
77. [eval-077 — join / loans](#eval-077)
78. [eval-078 — join / loans](#eval-078)
79. [eval-079 — join / loans](#eval-079)
80. [eval-080 — join / loans](#eval-080)
81. [eval-081 — join / clients](#eval-081)
82. [eval-082 — join / clients](#eval-082)
83. [eval-083 — join / clients](#eval-083)
84. [eval-084 — join / clients](#eval-084)
85. [eval-085 — join / clients](#eval-085)
86. [eval-086 — join / savings_accounts](#eval-086)
87. [eval-087 — join / savings_accounts](#eval-087)
88. [eval-088 — join / savings_accounts](#eval-088)
89. [eval-089 — join / savings_accounts](#eval-089)
90. [eval-090 — join / savings_accounts](#eval-090)
91. [eval-091 — subtype_join / groups_members](#eval-091)
92. [eval-092 — subtype_join / groups_members](#eval-092)
93. [eval-093 — subtype_join / groups_members](#eval-093)
94. [eval-094 — subtype_join / groups_members](#eval-094)
95. [eval-095 — subtype_join / groups_members](#eval-095)
96. [eval-096 — subtype_join / groups_members](#eval-096)
97. [eval-097 — subtype_join / groups_members](#eval-097)
98. [eval-098 — subtype_join / groups_members](#eval-098)
99. [eval-099 — subtype_join / groups_members](#eval-099)
100. [eval-100 — subtype_join / groups_members](#eval-100)
101. [eval-101 — subtype_join / nsg_meetings](#eval-101)
102. [eval-102 — subtype_join / nsg_meetings](#eval-102)
103. [eval-103 — subtype_join / nsg_meetings](#eval-103)
104. [eval-104 — subtype_join / nsg_meetings](#eval-104)
105. [eval-105 — subtype_join / nsg_meetings](#eval-105)
106. [eval-106 — subtype_join / collaterals](#eval-106)
107. [eval-107 — subtype_join / collaterals](#eval-107)
108. [eval-108 — subtype_join / collaterals](#eval-108)
109. [eval-109 — subtype_join / collaterals](#eval-109)
110. [eval-110 — subtype_join / collaterals](#eval-110)
111. [eval-111 — multi_table / loans](#eval-111)
112. [eval-112 — multi_table / loans](#eval-112)
113. [eval-113 — multi_table / loans](#eval-113)
114. [eval-114 — multi_table / loans](#eval-114)
115. [eval-115 — multi_table / loans](#eval-115)
116. [eval-116 — multi_table / clients](#eval-116)
117. [eval-117 — multi_table / clients](#eval-117)
118. [eval-118 — multi_table / clients](#eval-118)
119. [eval-119 — multi_table / clients](#eval-119)
120. [eval-120 — multi_table / clients](#eval-120)

## eval-001 — filter / clients

**Question:** How many individual clients are there?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Individual'
```

## eval-002 — filter / clients

**Question:** Count the individual clients in the dataset.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Individual'
```

## eval-003 — filter / clients

**Question:** What is the total number of individual clients?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Individual'
```

## eval-004 — filter / clients

**Question:** Show me the count of individual clients.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Individual'
```

## eval-005 — filter / clients

**Question:** Give the number of individual clients.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Individual'
```

## eval-006 — filter / clients

**Question:** How many group clients are there?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Group'
```

## eval-007 — filter / clients

**Question:** Count the group clients in the dataset.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Group'
```

## eval-008 — filter / clients

**Question:** What is the total number of group clients?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Group'
```

## eval-009 — filter / clients

**Question:** Show me the count of group clients.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Group'
```

## eval-010 — filter / clients

**Question:** Give the number of group clients.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE type = 'Group'
```

## eval-011 — filter / clients

**Question:** How many clients registered since 2020 are there?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2020-01-01'
```

## eval-012 — filter / clients

**Question:** Count the clients registered since 2020 in the dataset.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2020-01-01'
```

## eval-013 — filter / clients

**Question:** What is the total number of clients registered since 2020?

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2020-01-01'
```

## eval-014 — filter / clients

**Question:** Show me the count of clients registered since 2020.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2020-01-01'
```

## eval-015 — filter / clients

**Question:** Give the number of clients registered since 2020.

**Labels:** category `filter`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2020-01-01'
```

## eval-016 — filter / loans

**Question:** How many active loans are there?

**Labels:** category `filter`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

## eval-017 — filter / loans

**Question:** Count the active loans in the dataset.

**Labels:** category `filter`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

## eval-018 — filter / loans

**Question:** What is the total number of active loans?

**Labels:** category `filter`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

## eval-019 — filter / loans

**Question:** Show me the count of active loans.

**Labels:** category `filter`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

## eval-020 — filter / loans

**Question:** Give the number of active loans.

**Labels:** category `filter`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans WHERE status = 'Active'
```

## eval-021 — filter / savings_accounts

**Question:** How many active savings accounts are there?

**Labels:** category `filter`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

## eval-022 — filter / savings_accounts

**Question:** Count the active savings accounts in the dataset.

**Labels:** category `filter`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

## eval-023 — filter / savings_accounts

**Question:** What is the total number of active savings accounts?

**Labels:** category `filter`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

## eval-024 — filter / savings_accounts

**Question:** Show me the count of active savings accounts.

**Labels:** category `filter`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

## eval-025 — filter / savings_accounts

**Question:** Give the number of active savings accounts.

**Labels:** category `filter`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts WHERE status = 'Active'
```

## eval-026 — date / loans

**Question:** How many loan disbursement date range are there?

**Labels:** category `date`; pattern `loans`; tables: `loans`; columns: `loans.disbursed_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

## eval-027 — date / loans

**Question:** Count the loan disbursement date range in the dataset.

**Labels:** category `date`; pattern `loans`; tables: `loans`; columns: `loans.disbursed_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

## eval-028 — date / loans

**Question:** What is the total number of loan disbursement date range?

**Labels:** category `date`; pattern `loans`; tables: `loans`; columns: `loans.disbursed_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

## eval-029 — date / loans

**Question:** Show me the count of loan disbursement date range.

**Labels:** category `date`; pattern `loans`; tables: `loans`; columns: `loans.disbursed_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

## eval-030 — date / loans

**Question:** Give the number of loan disbursement date range.

**Labels:** category `date`; pattern `loans`; tables: `loans`; columns: `loans.disbursed_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(disbursed_date), max(disbursed_date) FROM loans
```

## eval-031 — date / repayments

**Question:** How many repayment date range are there?

**Labels:** category `date`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

## eval-032 — date / repayments

**Question:** Count the repayment date range in the dataset.

**Labels:** category `date`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

## eval-033 — date / repayments

**Question:** What is the total number of repayment date range?

**Labels:** category `date`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

## eval-034 — date / repayments

**Question:** Show me the count of repayment date range.

**Labels:** category `date`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

## eval-035 — date / repayments

**Question:** Give the number of repayment date range.

**Labels:** category `date`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT min(payment_date), max(payment_date) FROM repayments
```

## eval-036 — date / clients

**Question:** How many clients registered in 2021 are there?

**Labels:** category `date`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2021-01-01' AND registration_date < DATE '2022-01-01'
```

## eval-037 — date / clients

**Question:** Count the clients registered in 2021 in the dataset.

**Labels:** category `date`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2021-01-01' AND registration_date < DATE '2022-01-01'
```

## eval-038 — date / clients

**Question:** What is the total number of clients registered in 2021?

**Labels:** category `date`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2021-01-01' AND registration_date < DATE '2022-01-01'
```

## eval-039 — date / clients

**Question:** Show me the count of clients registered in 2021.

**Labels:** category `date`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2021-01-01' AND registration_date < DATE '2022-01-01'
```

## eval-040 — date / clients

**Question:** Give the number of clients registered in 2021.

**Labels:** category `date`; pattern `clients`; tables: `clients`; columns: `clients.registration_date`; relationships: none.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM clients WHERE registration_date >= DATE '2021-01-01' AND registration_date < DATE '2022-01-01'
```

## eval-041 — aggregation / loans

**Question:** How many loan counts by status are there?

**Labels:** category `aggregation`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*) FROM loans GROUP BY status ORDER BY status
```

## eval-042 — aggregation / loans

**Question:** Count the loan counts by status in the dataset.

**Labels:** category `aggregation`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*) FROM loans GROUP BY status ORDER BY status
```

## eval-043 — aggregation / loans

**Question:** What is the total number of loan counts by status?

**Labels:** category `aggregation`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*) FROM loans GROUP BY status ORDER BY status
```

## eval-044 — aggregation / loans

**Question:** Show me the count of loan counts by status.

**Labels:** category `aggregation`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*) FROM loans GROUP BY status ORDER BY status
```

## eval-045 — aggregation / loans

**Question:** Give the number of loan counts by status.

**Labels:** category `aggregation`; pattern `loans`; tables: `loans`; columns: `loans.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*) FROM loans GROUP BY status ORDER BY status
```

## eval-046 — aggregation / clients

**Question:** How many client counts by type are there?

**Labels:** category `aggregation`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT type, count(*) FROM clients GROUP BY type ORDER BY type
```

## eval-047 — aggregation / clients

**Question:** Count the client counts by type in the dataset.

**Labels:** category `aggregation`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT type, count(*) FROM clients GROUP BY type ORDER BY type
```

## eval-048 — aggregation / clients

**Question:** What is the total number of client counts by type?

**Labels:** category `aggregation`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT type, count(*) FROM clients GROUP BY type ORDER BY type
```

## eval-049 — aggregation / clients

**Question:** Show me the count of client counts by type.

**Labels:** category `aggregation`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT type, count(*) FROM clients GROUP BY type ORDER BY type
```

## eval-050 — aggregation / clients

**Question:** Give the number of client counts by type.

**Labels:** category `aggregation`; pattern `clients`; tables: `clients`; columns: `clients.type`; relationships: none.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT type, count(*) FROM clients GROUP BY type ORDER BY type
```

## eval-051 — aggregation / repayments

**Question:** How many repayment counts by year are there?

**Labels:** category `aggregation`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (6 rows).

**Reference SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

## eval-052 — aggregation / repayments

**Question:** Count the repayment counts by year in the dataset.

**Labels:** category `aggregation`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (6 rows).

**Reference SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

## eval-053 — aggregation / repayments

**Question:** What is the total number of repayment counts by year?

**Labels:** category `aggregation`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (6 rows).

**Reference SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

## eval-054 — aggregation / repayments

**Question:** Show me the count of repayment counts by year.

**Labels:** category `aggregation`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (6 rows).

**Reference SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

## eval-055 — aggregation / repayments

**Question:** Give the number of repayment counts by year.

**Labels:** category `aggregation`; pattern `repayments`; tables: `repayments`; columns: `repayments.payment_date`; relationships: none.

**Execution label:** `passed` (6 rows).

**Reference SQL:**

```sql
SELECT date_trunc('year', payment_date)::date, count(*) FROM repayments GROUP BY 1 ORDER BY 1
```

## eval-056 — aggregation / savings_accounts

**Question:** How many savings account counts and average balances by status are there?

**Labels:** category `aggregation`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.balance`, `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

## eval-057 — aggregation / savings_accounts

**Question:** Count the savings account counts and average balances by status in the dataset.

**Labels:** category `aggregation`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.balance`, `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

## eval-058 — aggregation / savings_accounts

**Question:** What is the total number of savings account counts and average balances by status?

**Labels:** category `aggregation`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.balance`, `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

## eval-059 — aggregation / savings_accounts

**Question:** Show me the count of savings account counts and average balances by status.

**Labels:** category `aggregation`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.balance`, `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

## eval-060 — aggregation / savings_accounts

**Question:** Give the number of savings account counts and average balances by status.

**Labels:** category `aggregation`; pattern `savings_accounts`; tables: `savings_accounts`; columns: `savings_accounts.balance`, `savings_accounts.status`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT status, count(*), round(avg(balance), 2) FROM savings_accounts GROUP BY status ORDER BY status
```

## eval-061 — aggregation / loan_products

**Question:** How many loan product counts by interest method are there?

**Labels:** category `aggregation`; pattern `loan_products`; tables: `loan_products`; columns: `loan_products.interest_method`; relationships: none.

**Execution label:** `passed` (2 rows).

**Reference SQL:**

```sql
SELECT interest_method, count(*) FROM loan_products GROUP BY interest_method ORDER BY interest_method
```

## eval-062 — aggregation / loan_products

**Question:** Count the loan product counts by interest method in the dataset.

**Labels:** category `aggregation`; pattern `loan_products`; tables: `loan_products`; columns: `loan_products.interest_method`; relationships: none.

**Execution label:** `passed` (2 rows).

**Reference SQL:**

```sql
SELECT interest_method, count(*) FROM loan_products GROUP BY interest_method ORDER BY interest_method
```

## eval-063 — aggregation / loan_products

**Question:** What is the total number of loan product counts by interest method?

**Labels:** category `aggregation`; pattern `loan_products`; tables: `loan_products`; columns: `loan_products.interest_method`; relationships: none.

**Execution label:** `passed` (2 rows).

**Reference SQL:**

```sql
SELECT interest_method, count(*) FROM loan_products GROUP BY interest_method ORDER BY interest_method
```

## eval-064 — aggregation / loan_products

**Question:** Show me the count of loan product counts by interest method.

**Labels:** category `aggregation`; pattern `loan_products`; tables: `loan_products`; columns: `loan_products.interest_method`; relationships: none.

**Execution label:** `passed` (2 rows).

**Reference SQL:**

```sql
SELECT interest_method, count(*) FROM loan_products GROUP BY interest_method ORDER BY interest_method
```

## eval-065 — aggregation / loan_products

**Question:** Give the number of loan product counts by interest method.

**Labels:** category `aggregation`; pattern `loan_products`; tables: `loan_products`; columns: `loan_products.interest_method`; relationships: none.

**Execution label:** `passed` (2 rows).

**Reference SQL:**

```sql
SELECT interest_method, count(*) FROM loan_products GROUP BY interest_method ORDER BY interest_method
```

## eval-066 — aggregation / savings_products

**Question:** How many savings product counts by frequency are there?

**Labels:** category `aggregation`; pattern `savings_products`; tables: `savings_products`; columns: `savings_products.frequency`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT frequency, count(*) FROM savings_products GROUP BY frequency ORDER BY frequency
```

## eval-067 — aggregation / savings_products

**Question:** Count the savings product counts by frequency in the dataset.

**Labels:** category `aggregation`; pattern `savings_products`; tables: `savings_products`; columns: `savings_products.frequency`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT frequency, count(*) FROM savings_products GROUP BY frequency ORDER BY frequency
```

## eval-068 — aggregation / savings_products

**Question:** What is the total number of savings product counts by frequency?

**Labels:** category `aggregation`; pattern `savings_products`; tables: `savings_products`; columns: `savings_products.frequency`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT frequency, count(*) FROM savings_products GROUP BY frequency ORDER BY frequency
```

## eval-069 — aggregation / savings_products

**Question:** Show me the count of savings product counts by frequency.

**Labels:** category `aggregation`; pattern `savings_products`; tables: `savings_products`; columns: `savings_products.frequency`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT frequency, count(*) FROM savings_products GROUP BY frequency ORDER BY frequency
```

## eval-070 — aggregation / savings_products

**Question:** Give the number of savings product counts by frequency.

**Labels:** category `aggregation`; pattern `savings_products`; tables: `savings_products`; columns: `savings_products.frequency`; relationships: none.

**Execution label:** `passed` (3 rows).

**Reference SQL:**

```sql
SELECT frequency, count(*) FROM savings_products GROUP BY frequency ORDER BY frequency
```

## eval-071 — join / loans

**Question:** How many loans linked to clients are there?

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans l JOIN clients c ON l.client_id = c.id
```

## eval-072 — join / loans

**Question:** Count the loans linked to clients in the dataset.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans l JOIN clients c ON l.client_id = c.id
```

## eval-073 — join / loans

**Question:** What is the total number of loans linked to clients?

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans l JOIN clients c ON l.client_id = c.id
```

## eval-074 — join / loans

**Question:** Show me the count of loans linked to clients.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans l JOIN clients c ON l.client_id = c.id
```

## eval-075 — join / loans

**Question:** Give the number of loans linked to clients.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM loans l JOIN clients c ON l.client_id = c.id
```

## eval-076 — join / loans

**Question:** How many loan counts by client type are there?

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `clients.type`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT c.type, count(*) FROM loans l JOIN clients c ON l.client_id = c.id GROUP BY c.type ORDER BY c.type
```

## eval-077 — join / loans

**Question:** Count the loan counts by client type in the dataset.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `clients.type`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT c.type, count(*) FROM loans l JOIN clients c ON l.client_id = c.id GROUP BY c.type ORDER BY c.type
```

## eval-078 — join / loans

**Question:** What is the total number of loan counts by client type?

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `clients.type`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT c.type, count(*) FROM loans l JOIN clients c ON l.client_id = c.id GROUP BY c.type ORDER BY c.type
```

## eval-079 — join / loans

**Question:** Show me the count of loan counts by client type.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `clients.type`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT c.type, count(*) FROM loans l JOIN clients c ON l.client_id = c.id GROUP BY c.type ORDER BY c.type
```

## eval-080 — join / loans

**Question:** Give the number of loan counts by client type.

**Labels:** category `join`; pattern `loans`; tables: `clients`, `loans`; columns: `clients.id`, `clients.type`, `loans.client_id`; relationships: `loans.client_id__clients.id`.

**Execution label:** `passed` (4 rows).

**Reference SQL:**

```sql
SELECT c.type, count(*) FROM loans l JOIN clients c ON l.client_id = c.id GROUP BY c.type ORDER BY c.type
```

## eval-081 — join / clients

**Question:** How many client counts by branch are there?

**Labels:** category `join`; pattern `clients`; tables: `branches`, `clients`; columns: `branches.id`, `branches.name`, `clients.branch_id`; relationships: `clients.branch_id__branches.id`.

**Execution label:** `passed` (12 rows).

**Reference SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

## eval-082 — join / clients

**Question:** Count the client counts by branch in the dataset.

**Labels:** category `join`; pattern `clients`; tables: `branches`, `clients`; columns: `branches.id`, `branches.name`, `clients.branch_id`; relationships: `clients.branch_id__branches.id`.

**Execution label:** `passed` (12 rows).

**Reference SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

## eval-083 — join / clients

**Question:** What is the total number of client counts by branch?

**Labels:** category `join`; pattern `clients`; tables: `branches`, `clients`; columns: `branches.id`, `branches.name`, `clients.branch_id`; relationships: `clients.branch_id__branches.id`.

**Execution label:** `passed` (12 rows).

**Reference SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

## eval-084 — join / clients

**Question:** Show me the count of client counts by branch.

**Labels:** category `join`; pattern `clients`; tables: `branches`, `clients`; columns: `branches.id`, `branches.name`, `clients.branch_id`; relationships: `clients.branch_id__branches.id`.

**Execution label:** `passed` (12 rows).

**Reference SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

## eval-085 — join / clients

**Question:** Give the number of client counts by branch.

**Labels:** category `join`; pattern `clients`; tables: `branches`, `clients`; columns: `branches.id`, `branches.name`, `clients.branch_id`; relationships: `clients.branch_id__branches.id`.

**Execution label:** `passed` (12 rows).

**Reference SQL:**

```sql
SELECT b.name, count(*) FROM clients c JOIN branches b ON c.branch_id = b.id GROUP BY b.name ORDER BY b.name
```

## eval-086 — join / savings_accounts

**Question:** How many savings accounts linked to clients are there?

**Labels:** category `join`; pattern `savings_accounts`; tables: `clients`, `savings_accounts`; columns: `clients.id`, `savings_accounts.client_id`; relationships: `savings_accounts.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts s JOIN clients c ON s.client_id = c.id
```

## eval-087 — join / savings_accounts

**Question:** Count the savings accounts linked to clients in the dataset.

**Labels:** category `join`; pattern `savings_accounts`; tables: `clients`, `savings_accounts`; columns: `clients.id`, `savings_accounts.client_id`; relationships: `savings_accounts.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts s JOIN clients c ON s.client_id = c.id
```

## eval-088 — join / savings_accounts

**Question:** What is the total number of savings accounts linked to clients?

**Labels:** category `join`; pattern `savings_accounts`; tables: `clients`, `savings_accounts`; columns: `clients.id`, `savings_accounts.client_id`; relationships: `savings_accounts.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts s JOIN clients c ON s.client_id = c.id
```

## eval-089 — join / savings_accounts

**Question:** Show me the count of savings accounts linked to clients.

**Labels:** category `join`; pattern `savings_accounts`; tables: `clients`, `savings_accounts`; columns: `clients.id`, `savings_accounts.client_id`; relationships: `savings_accounts.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts s JOIN clients c ON s.client_id = c.id
```

## eval-090 — join / savings_accounts

**Question:** Give the number of savings accounts linked to clients.

**Labels:** category `join`; pattern `savings_accounts`; tables: `clients`, `savings_accounts`; columns: `clients.id`, `savings_accounts.client_id`; relationships: `savings_accounts.client_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM savings_accounts s JOIN clients c ON s.client_id = c.id
```

## eval-091 — subtype_join / groups_members

**Question:** How many membership rows linked to Group clients are there?

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.group_id`; relationships: `groups_members.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients g ON gm.group_id = g.id AND g.type = 'Group'
```

## eval-092 — subtype_join / groups_members

**Question:** Count the membership rows linked to Group clients in the dataset.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.group_id`; relationships: `groups_members.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients g ON gm.group_id = g.id AND g.type = 'Group'
```

## eval-093 — subtype_join / groups_members

**Question:** What is the total number of membership rows linked to Group clients?

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.group_id`; relationships: `groups_members.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients g ON gm.group_id = g.id AND g.type = 'Group'
```

## eval-094 — subtype_join / groups_members

**Question:** Show me the count of membership rows linked to Group clients.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.group_id`; relationships: `groups_members.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients g ON gm.group_id = g.id AND g.type = 'Group'
```

## eval-095 — subtype_join / groups_members

**Question:** Give the number of membership rows linked to Group clients.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.group_id`; relationships: `groups_members.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients g ON gm.group_id = g.id AND g.type = 'Group'
```

## eval-096 — subtype_join / groups_members

**Question:** How many membership rows linked to Individual clients are there?

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.member_id`; relationships: `groups_members.member_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients m ON gm.member_id = m.id AND m.type = 'Individual'
```

## eval-097 — subtype_join / groups_members

**Question:** Count the membership rows linked to Individual clients in the dataset.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.member_id`; relationships: `groups_members.member_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients m ON gm.member_id = m.id AND m.type = 'Individual'
```

## eval-098 — subtype_join / groups_members

**Question:** What is the total number of membership rows linked to Individual clients?

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.member_id`; relationships: `groups_members.member_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients m ON gm.member_id = m.id AND m.type = 'Individual'
```

## eval-099 — subtype_join / groups_members

**Question:** Show me the count of membership rows linked to Individual clients.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.member_id`; relationships: `groups_members.member_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients m ON gm.member_id = m.id AND m.type = 'Individual'
```

## eval-100 — subtype_join / groups_members

**Question:** Give the number of membership rows linked to Individual clients.

**Labels:** category `subtype_join`; pattern `groups_members`; tables: `clients`, `groups_members`; columns: `clients.id`, `clients.type`, `groups_members.member_id`; relationships: `groups_members.member_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM groups_members gm JOIN clients m ON gm.member_id = m.id AND m.type = 'Individual'
```

## eval-101 — subtype_join / nsg_meetings

**Question:** How many NSG meetings linked to NSG clients are there?

**Labels:** category `subtype_join`; pattern `nsg_meetings`; tables: `clients`, `nsg_meetings`; columns: `clients.id`, `clients.type`, `nsg_meetings.group_id`; relationships: `nsg_meetings.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM nsg_meetings n JOIN clients c ON n.group_id = c.id AND c.type = 'NSG'
```

## eval-102 — subtype_join / nsg_meetings

**Question:** Count the NSG meetings linked to NSG clients in the dataset.

**Labels:** category `subtype_join`; pattern `nsg_meetings`; tables: `clients`, `nsg_meetings`; columns: `clients.id`, `clients.type`, `nsg_meetings.group_id`; relationships: `nsg_meetings.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM nsg_meetings n JOIN clients c ON n.group_id = c.id AND c.type = 'NSG'
```

## eval-103 — subtype_join / nsg_meetings

**Question:** What is the total number of NSG meetings linked to NSG clients?

**Labels:** category `subtype_join`; pattern `nsg_meetings`; tables: `clients`, `nsg_meetings`; columns: `clients.id`, `clients.type`, `nsg_meetings.group_id`; relationships: `nsg_meetings.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM nsg_meetings n JOIN clients c ON n.group_id = c.id AND c.type = 'NSG'
```

## eval-104 — subtype_join / nsg_meetings

**Question:** Show me the count of NSG meetings linked to NSG clients.

**Labels:** category `subtype_join`; pattern `nsg_meetings`; tables: `clients`, `nsg_meetings`; columns: `clients.id`, `clients.type`, `nsg_meetings.group_id`; relationships: `nsg_meetings.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM nsg_meetings n JOIN clients c ON n.group_id = c.id AND c.type = 'NSG'
```

## eval-105 — subtype_join / nsg_meetings

**Question:** Give the number of NSG meetings linked to NSG clients.

**Labels:** category `subtype_join`; pattern `nsg_meetings`; tables: `clients`, `nsg_meetings`; columns: `clients.id`, `clients.type`, `nsg_meetings.group_id`; relationships: `nsg_meetings.group_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM nsg_meetings n JOIN clients c ON n.group_id = c.id AND c.type = 'NSG'
```

## eval-106 — subtype_join / collaterals

**Question:** How many collaterals linked to client owners of any type are there?

**Labels:** category `subtype_join`; pattern `collaterals`; tables: `clients`, `collaterals`; columns: `clients.id`, `collaterals.owner_id`; relationships: `collaterals.owner_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM collaterals x JOIN clients c ON x.owner_id = c.id
```

## eval-107 — subtype_join / collaterals

**Question:** Count the collaterals linked to client owners of any type in the dataset.

**Labels:** category `subtype_join`; pattern `collaterals`; tables: `clients`, `collaterals`; columns: `clients.id`, `collaterals.owner_id`; relationships: `collaterals.owner_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM collaterals x JOIN clients c ON x.owner_id = c.id
```

## eval-108 — subtype_join / collaterals

**Question:** What is the total number of collaterals linked to client owners of any type?

**Labels:** category `subtype_join`; pattern `collaterals`; tables: `clients`, `collaterals`; columns: `clients.id`, `collaterals.owner_id`; relationships: `collaterals.owner_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM collaterals x JOIN clients c ON x.owner_id = c.id
```

## eval-109 — subtype_join / collaterals

**Question:** Show me the count of collaterals linked to client owners of any type.

**Labels:** category `subtype_join`; pattern `collaterals`; tables: `clients`, `collaterals`; columns: `clients.id`, `collaterals.owner_id`; relationships: `collaterals.owner_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM collaterals x JOIN clients c ON x.owner_id = c.id
```

## eval-110 — subtype_join / collaterals

**Question:** Give the number of collaterals linked to client owners of any type.

**Labels:** category `subtype_join`; pattern `collaterals`; tables: `clients`, `collaterals`; columns: `clients.id`, `collaterals.owner_id`; relationships: `collaterals.owner_id__clients.id`.

**Execution label:** `passed` (1 rows).

**Reference SQL:**

```sql
SELECT count(*) FROM collaterals x JOIN clients c ON x.owner_id = c.id
```

## eval-111 — multi_table / loans

**Question:** How many loan counts by product with a funding line are there?

**Labels:** category `multi_table`; pattern `loans`; tables: `funding_lines`, `loan_products`, `loans`; columns: `funding_lines.id`, `loan_products.id`, `loan_products.name`, `loans.funding_line_id`, `loans.product_id`; relationships: `loans.funding_line_id__funding_lines.id`, `loans.product_id__loan_products.id`.

**Execution label:** `passed` (38 rows).

**Reference SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

## eval-112 — multi_table / loans

**Question:** Count the loan counts by product with a funding line in the dataset.

**Labels:** category `multi_table`; pattern `loans`; tables: `funding_lines`, `loan_products`, `loans`; columns: `funding_lines.id`, `loan_products.id`, `loan_products.name`, `loans.funding_line_id`, `loans.product_id`; relationships: `loans.funding_line_id__funding_lines.id`, `loans.product_id__loan_products.id`.

**Execution label:** `passed` (38 rows).

**Reference SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

## eval-113 — multi_table / loans

**Question:** What is the total number of loan counts by product with a funding line?

**Labels:** category `multi_table`; pattern `loans`; tables: `funding_lines`, `loan_products`, `loans`; columns: `funding_lines.id`, `loan_products.id`, `loan_products.name`, `loans.funding_line_id`, `loans.product_id`; relationships: `loans.funding_line_id__funding_lines.id`, `loans.product_id__loan_products.id`.

**Execution label:** `passed` (38 rows).

**Reference SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

## eval-114 — multi_table / loans

**Question:** Show me the count of loan counts by product with a funding line.

**Labels:** category `multi_table`; pattern `loans`; tables: `funding_lines`, `loan_products`, `loans`; columns: `funding_lines.id`, `loan_products.id`, `loan_products.name`, `loans.funding_line_id`, `loans.product_id`; relationships: `loans.funding_line_id__funding_lines.id`, `loans.product_id__loan_products.id`.

**Execution label:** `passed` (38 rows).

**Reference SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

## eval-115 — multi_table / loans

**Question:** Give the number of loan counts by product with a funding line.

**Labels:** category `multi_table`; pattern `loans`; tables: `funding_lines`, `loan_products`, `loans`; columns: `funding_lines.id`, `loan_products.id`, `loan_products.name`, `loans.funding_line_id`, `loans.product_id`; relationships: `loans.funding_line_id__funding_lines.id`, `loans.product_id__loan_products.id`.

**Execution label:** `passed` (38 rows).

**Reference SQL:**

```sql
SELECT p.name, count(*) FROM loans l JOIN loan_products p ON l.product_id = p.id JOIN funding_lines f ON l.funding_line_id = f.id GROUP BY p.name ORDER BY p.name
```

## eval-116 — multi_table / clients

**Question:** How many clients by district through their city are there?

**Labels:** category `multi_table`; pattern `clients`; tables: `cities`, `clients`, `districts`; columns: `cities.district_id`, `cities.id`, `clients.city_id`, `districts.id`, `districts.name`; relationships: `cities.district_id__districts.id`, `clients.city_id__cities.id`.

**Execution label:** `passed` (11 rows).

**Reference SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

## eval-117 — multi_table / clients

**Question:** Count the clients by district through their city in the dataset.

**Labels:** category `multi_table`; pattern `clients`; tables: `cities`, `clients`, `districts`; columns: `cities.district_id`, `cities.id`, `clients.city_id`, `districts.id`, `districts.name`; relationships: `cities.district_id__districts.id`, `clients.city_id__cities.id`.

**Execution label:** `passed` (11 rows).

**Reference SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

## eval-118 — multi_table / clients

**Question:** What is the total number of clients by district through their city?

**Labels:** category `multi_table`; pattern `clients`; tables: `cities`, `clients`, `districts`; columns: `cities.district_id`, `cities.id`, `clients.city_id`, `districts.id`, `districts.name`; relationships: `cities.district_id__districts.id`, `clients.city_id__cities.id`.

**Execution label:** `passed` (11 rows).

**Reference SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

## eval-119 — multi_table / clients

**Question:** Show me the count of clients by district through their city.

**Labels:** category `multi_table`; pattern `clients`; tables: `cities`, `clients`, `districts`; columns: `cities.district_id`, `cities.id`, `clients.city_id`, `districts.id`, `districts.name`; relationships: `cities.district_id__districts.id`, `clients.city_id__cities.id`.

**Execution label:** `passed` (11 rows).

**Reference SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```

## eval-120 — multi_table / clients

**Question:** Give the number of clients by district through their city.

**Labels:** category `multi_table`; pattern `clients`; tables: `cities`, `clients`, `districts`; columns: `cities.district_id`, `cities.id`, `clients.city_id`, `districts.id`, `districts.name`; relationships: `cities.district_id__districts.id`, `clients.city_id__cities.id`.

**Execution label:** `passed` (11 rows).

**Reference SQL:**

```sql
SELECT d.name, count(*) FROM clients c JOIN cities ci ON c.city_id = ci.id JOIN districts d ON ci.district_id = d.id GROUP BY d.name ORDER BY d.name
```
