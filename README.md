---
license: cc0-1.0
language:
- en
size_categories:
- 10M<n<100M
tags:
- finance
---
# The Finance data from Yahoo!

<table border=1 cellpadding=10><tr><td>

#### \*\*\* Key Points to Note \*\*\*

---

**All market data is sourced from Yahoo!Ⓡ Finance, Nasdaq!Ⓡ, and the U.S. Department of the Treasury via publicly available APIs, and is intended for research and educational purposes.**

I will update the data regularly. Feel free to follow this project and use the data for free.

Each time the data is updated, I will release a new version under a tag. The version format is `dt=yyyy-mm-dd`, where `yyyy-mm-dd` indicates the date of the latest data.

</td></tr></table>

### Data Usage Instructions
#### 1. stock_profile
The data is sourced from Yahoo Finance 
(`https://finance.yahoo.com/quote/{$symbol}/profile/`).

Below is the table structure described in DuckDB:

| Column Name           | Column Type | Null | Key | Default | Extra |
|-----------------------|-------------|------|-----|---------|-------|
| symbol                | VARCHAR     | YES  |     |         |       |
| address               | VARCHAR     | YES  |     |         |       |
| city                  | VARCHAR     | YES  |     |         |       |
| country               | VARCHAR     | YES  |     |         |       |
| phone                 | VARCHAR     | YES  |     |         |       |
| zip                   | VARCHAR     | YES  |     |         |       |
| industry              | VARCHAR     | YES  |     |         |       |
| sector                | VARCHAR     | YES  |     |         |       |
| long_business_summary | VARCHAR     | YES  |     |         |       |
| full_time_employees   | INTEGER     | YES  |     |         |       |
| report_date           | VARCHAR     | YES  |     |         |       |

You can access the data using [DuckDB](https://shell.duckdb.org/):

```SQL
select * from 
    'https://huggingface.co/datasets/bwzheng2010/yahoo-finance-data/resolve/main/stock_profile/stock_profile.parquet' 
where symbol='TSLA';
```

### P.S.

Please drop me a note with any feedback you have.

**[Bowen Zheng](mailto:bwzheng2010@gmail.com)**