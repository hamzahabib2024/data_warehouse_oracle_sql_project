# Oracle Data Warehouse

A data warehouse that turns raw sales files from two business systems into tables ready for analysis. I built the data model, the SQL and the quality checks.

![Data flow from the source files through bronze, silver and gold](docs/Data_Flow.drawio.png)

## The three layers

| Layer | What it does |
|---|---|
| **Bronze** | Keeps the data exactly as it arrived, loaded with SQL*Loader |
| **Silver** | Cleans and standardises it in one repeatable procedure |
| **Gold** | Presents customers, products and sales as views for reporting |

It covers about 60,000 sales lines and 18,000 customers, from six CSV files.

![Gold layer data model](docs/DATA_MODEL.drawio.png)

## Hardest problem I solved

Some sales had a total that didn't match the quantity and price. Some dates were stored as the number 0, and the same product appeared several times with no reliable end date for each version.

I wrote a rule for each case. Wrong totals are recalculated from quantity and price, and impossible dates become empty instead of misleading. Each product version ends the day before the next one starts. When a customer appears twice, the newest record is kept.

The rules are in [`processing_standardization_silver.sql`](scripts/silver/processing_standardization_silver.sql).

## Built with

Oracle SQL, PL/SQL, SQL*Loader, draw.io

## Run it

You need an Oracle database, SQL*Loader and an admin user.

1. Run `scripts/bronze/creating_users.sql`. Change the sample passwords first.
2. Run `scripts/bronze/ddl_bronze.sql`, then load the files in `dataset/` using the control files in `scripts/bronze/LOAD_DATA_ TO_TABLES/`.
3. Run `scripts/bronze/granting_privilage_to_silver.sql`, then the two scripts in `scripts/silver/`. Create the tables first.
4. Run `scripts/gold/granting_Previlages_to_goldLayer.sql`, then the three gold views in order.
5. Check the results with `tests/tests_silver.sql` and `tests/tests_gold.sql`.
