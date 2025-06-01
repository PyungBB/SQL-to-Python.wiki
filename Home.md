| **Task**              | **SQL**                                 | **Python (pandas)**                       |
| --------------------- | --------------------------------------- | ----------------------------------------- |
| Select columns        | SELECT col1, col2 FROM table          | df[['col1', 'col2']]                    |
| Filter rows           | WHERE col1 = 'A'                      | df[df['col1'] == 'A']                   |
| Sort rows             | ORDER BY col1 DESC                    | df.sort_values('col1', ascending=False) |
| Limit rows            | LIMIT 10                              | df.head(10)                             |
| Group and aggregate   | GROUP BY col1; SUM(col2)              | df.groupby('col1')['col2'].sum()        |
| Join tables           | SELECT * FROM A JOIN B ON A.id = B.id | pd.merge(A, B, on='id')                 |
| Create column (alias) | SELECT col1 * 2 AS col2 FROM table    | df['col2'] = df['col1'] * 2             |


| **Task**          | **SQL**                                           | **Python (pandas)**                  |
| ----------------- | ------------------------------------------------- | ------------------------------------ |
| Average           | SELECT AVG(salary) FROM employees               | df['salary'].mean()                |
| Count             | SELECT COUNT(*) FROM employees                  | len(df) or df.shape[0]           |
| Count with filter | SELECT COUNT(*) FROM employees WHERE dept='HR'  | df[df['dept'] == 'HR'].shape[0]    |
| Minimum / Maximum | SELECT MIN(age), MAX(age)                       | df['age'].min(), df['age'].max() |
| Sum by group      | SELECT dept, SUM(salary) FROM emp GROUP BY dept | df.groupby('dept')['salary'].sum() |


| **Task**        | **SQL**                             | **Python (pandas)**                      |
| --------------- | ----------------------------------- | ---------------------------------------- |
| Remove nulls    | WHERE col IS NOT NULL             | df[df['col'].notnull()]                |
| Replace nulls   | COALESCE(col, 'Unknown')          | df['col'].fillna('Unknown')            |
| Rename column   | SELECT col1 AS new_col FROM table | df.rename(columns={'col1': 'new_col'}) |
| Drop duplicates | SELECT DISTINCT * FROM table      | df.drop_duplicates()                   |


| **Task**        | **SQL**                                            | **Python (pandas)**                    |
| --------------- | -------------------------------------------------- | -------------------------------------- |
| Inner Join      | SELECT * FROM A JOIN B ON A.id = B.id            | pd.merge(A, B, on='id')              |
| Left Join       | SELECT * FROM A LEFT JOIN B ON A.id = B.id       | pd.merge(A, B, on='id', how='left')  |
| Right Join      | SELECT * FROM A RIGHT JOIN B ON A.id = B.id      | pd.merge(A, B, on='id', how='right') |
| Full Outer Join | SELECT * FROM A FULL OUTER JOIN B ON A.id = B.id | pd.merge(A, B, on='id', how='outer') |

| **Task**                      | **SQL**                                            | **Python (pandas)**                                                      |     |   |              |                                                              |
| ----------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------ | --- | - | ------------ | ------------------------------------------------------------ |
| Add new column                | SELECT salary * 1.2 AS bonus FROM emp            | df['bonus'] = df['salary'] * 1.2                                       |     |   |              |                                                              |
| Conditional logic (CASE WHEN) | CASE WHEN age > 18 THEN 'Adult' ELSE 'Minor' END | df['type'] = df['age'].apply(lambda x: 'Adult' if x > 18 else 'Minor') |     |   |              |                                                              |
| String concatenation          | \SELECT first\_name                               |                                                                          | ' ' |   | last\_name\ | df['full_name'] = df['first_name'] + ' ' + df['last_name'] |


| **Task**                     | **SQL**                                                      | **Python (pandas)**                                                                        |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Row number per group         | ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) | df['row_num'] = df.sort_values('salary', ascending=False).groupby('dept').cumcount() + 1 |
| Running total                | SUM(salary) OVER (PARTITION BY dept ORDER BY hire_date)    | df['running_total'] = df.sort_values('hire_date').groupby('dept')['salary'].cumsum()     |
| Lag / Previous row           | LAG(salary, 1) OVER (PARTITION BY dept ORDER BY hire_date) | df['prev_salary'] = df.sort_values('hire_date').groupby('dept')['salary'].shift(1)       |
| Difference from previous row | salary - LAG(salary) OVER (...)                            | df['salary_diff'] = df['salary'] - df['salary'].shift(1)                                 |


| **Task**                   | **SQL**                                            | **Python (pandas)**                                                 |
| -------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- |
| Convert to date            | CAST(col AS DATE)                                | df['col'] = pd.to_datetime(df['col'])                             |
| Extract year / month / day | EXTRACT(YEAR FROM date_col)                      | df['year'] = df['date_col'].dt.year (also .month, .day, etc.) |
| Date difference (in days)  | DATEDIFF(day, start, end)                        | (df['end'] - df['start']).dt.days                                 |
| Add time                   | DATE_ADD(start, INTERVAL 1 MONTH)                | df['start'] + pd.DateOffset(months=1)                             |
| Filter by date range       | WHERE date BETWEEN '2024-01-01' AND '2024-12-31' | df[(df['date'] >= '2024-01-01') & (df['date'] <= '2024-12-31')]   |


| **Task**              | **SQL**                                | **Python (pandas)**                                           |
| --------------------- | -------------------------------------- | ------------------------------------------------------------- |
| Pivot table           | PIVOT(SUM(sales) FOR month IN (...)) | df.pivot(index='region', columns='month', values='sales')   |
| Grouped summary table | (often GROUP BY with multiple aggs)  | df.groupby('region').agg({'sales': ['sum', 'mean']})        |
| Unpivot / melt        | UNPIVOT(col1, col2, col3)            | df.melt(id_vars='id', var_name='month', value_name='sales') |
