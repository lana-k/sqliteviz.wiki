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
