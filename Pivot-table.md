<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Pivot table UI](#pivot-table-ui)
- [Pivot table SQL](#pivot-table-sql)
	- [Static columns](#static-columns)
	- [Dynamic columns](#dynamic-columns)

<!-- /TOC -->

# Pivot table UI

Sqliteviz allows building pivot tables and visualizing them. To build a pivot
run a query to get data. Then open visualisation panel by clicking <img
src="./img/visualisation.svg"/> in any of the two side toolbars and choose a
pivot mode by clicking <img src="./img/pivot.svg"/>.

A pivot visualisation has the following settings:

- Columns – choose one or more column names from the result set. The values in
  the chosen columns will be column names of the pivot table.
- Rows – choose one or more column names from the result set. The values in the
  chosen columns will be row names of the pivot table.
- Order of columns and rows.
- Aggregator and its arguments – a function which will be used for pivot cell
  calculation. An aggregator can have from zero to two arguments. An aggregator
  argument is one of the columns of the result set.
- View – pivot table visualisation. It can be a table, a heatmap, a chart,
  etc. See some examples of different views of the same pivot table below.

<p align="center">
   <img class="figure" src="./img/Screenshot_pivot_table.png" width="900"/>
</p>
<p align="center">
  <sub>
    Fig. 1: Table
  </sub>
</p>

<p align="center">
   <img class="figure" src="./img/Screenshot_pivot_heatmap.png" width="900"/>
</p>
<p align="center">
  <sub>
    Fig. 2: Heatmap
  </sub>
</p>

<p align="center">
   <img class="figure" src="./img/Screenshot_pivot_barchart.png" width="900"/>
</p>
<p align="center">
  <sub>
    Fig. 3: Horizontal Stacked Bar Chart
  </sub>
</p>

There are several built-in chart views for a pivot. But you can build your own
with `Custom chart` view (fig. 4).

<p align="center">
   <img class="figure" src="./img/Screenshot_pivot_custom chart.png"
    width="900"/>
</p>
<p align="center">
  <sub>
    Fig. 4: Custom Chart
  </sub>
</p>

> **Note:**  You can switch to other pivot views and back to `Custom chart` –
> all your custom chart settings will be remembered. But if you switch the
> visualisation mode from pivot to any other mode, unsaved changes will be lost.

You can render any visualisation as an image by clicking <img
src="./img/camera.svg"/>.

# Pivot table SQL

This section explores how to build Pivot tables in SQLite, which doesn't have a
special constructs like `PIVOT` or `CROSSTAB` in its SQL dialect.

## Static columns

If the columns for a pivot table are known beforehand, it's possible to write an
SQL query to create a pivot table. This example uses World Bank [country
indicators][1]. This query calculates average fertility and life expectancy for
a few country groups.

```sql
SELECT
  "Country Name",
  AVG(IIF(FLOOR(year / 10) = 196 AND "Indicator Name" LIKE 'Fertility rate%', value, NULL)) AS "FR 196x",
  AVG(IIF(FLOOR(year / 10) = 196 AND "Indicator Name" LIKE 'Life expectancy%', value, NULL)) AS "LE 196x",
  AVG(IIF(FLOOR(year / 10) = 197 AND "Indicator Name" LIKE 'Fertility rate%', value, NULL)) AS "FR 197x",
  AVG(IIF(FLOOR(year / 10) = 197 AND "Indicator Name" LIKE 'Life expectancy%', value, NULL)) AS "LE 197x",
  AVG(IIF(FLOOR(year / 10) = 198 AND "Indicator Name" LIKE 'Fertility rate%', value, NULL)) AS "FR 198x",
  AVG(IIF(FLOOR(year / 10) = 198 AND "Indicator Name" LIKE 'Life expectancy%', value, NULL)) AS "LE 198x",
  AVG(IIF(FLOOR(year / 10) = 199 AND "Indicator Name" LIKE 'Fertility rate%', value, NULL)) AS "FR 199x",
  AVG(IIF(FLOOR(year / 10) = 199 AND "Indicator Name" LIKE 'Life expectancy%', value, NULL)) AS "LE 199x",
  AVG(IIF(FLOOR(year / 10) = 200 AND "Indicator Name" LIKE 'Fertility rate%', value, NULL)) AS "FR 200x",
  AVG(IIF(FLOOR(year / 10) = 200 AND "Indicator Name" LIKE 'Life expectancy%', value, NULL)) AS "LE 200x"
FROM country_indicators
WHERE "Country Name" IN(
  'Arab World',
  'Central Europe and the Baltics',
  'East Asia & Pacific',
  'European Union',
  'Latin America & Caribbean',
  'High income',
  'Middle income',
  'Low income'  
)
GROUP BY 1
ORDER BY
  CASE "Country Name"
    WHEN 'High income' THEN 1
    WHEN 'Middle income' THEN 2
    WHEN 'Low income' THEN 3    
    WHEN 'European Union' THEN 4
    WHEN 'Central Europe and the Baltics' THEN 5
    WHEN 'East Asia & Pacific' THEN 6
    WHEN 'Latin America & Caribbean' THEN 7
    WHEN 'Arab World' THEN 8      
    ELSE 99
  END
```

## Dynamic columns

SQLite in sqliteviz is built with [pivot_vtab][2] extension. The same result set
can be fetch with this query.

```sql
CREATE VIRTUAL TABLE temp.pivot USING pivot_vtab(
  (
    WITH t(country_name) AS (VALUES
      ('High income'),
      ('Middle income'),
      ('Low income'),
      ('European Union'),
      ('Central Europe and the Baltics'),
      ('East Asia & Pacific'),
      ('Latin America & Caribbean'),
      ('Arab World')
    )
    SELECT country_name FROM t
  ),
  (
    SELECT
      FLOOR(year / 10) || '|' || "Indicator Name" column_key,
      CASE
        WHEN "Indicator Name" LIKE 'Fertility rate%' THEN 'FR'
        WHEN "Indicator Name" LIKE 'Life expectancy%' THEN 'LE'
      END || ' ' || FLOOR(year / 10) || 'x' column_name
    FROM country_indicators     
    WHERE
      "Indicator Name" LIKE 'Fertility rate%'
      OR "Indicator Name" LIKE 'Life expectancy%'
    GROUP BY 1
  ),   
  (
    SELECT AVG(value)
    FROM country_indicators
    WHERE
      "Country Name" = :country_name
      AND FLOOR(year / 10) || '|' || "Indicator Name" = :column_key
  )
);
SELECT * FROM pivot
```

[1]: https://github.com/plotly/datasets/blob/master/country_indicators.csv
[2]: https://github.com/jakethaw/pivot_vtab
