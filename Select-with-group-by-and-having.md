In SQL, sometimes you need to use aggregation functions like sum(), count(), min(), etcetera.

If you try to select a column and an aggregation function, you will take wrong data. This happens because you need to use Group By operand.

In GROUP BY you put all columns specified in SELECT that are not part of aggregation functions.

E.g:<br>
`SELECT category,count(productID)`<br>
`FROM ....`<br>
`WHERE ...`<br>
`GROUP BY category;`<br>

If you want to put condition on aggregation functions or  columns that are part of group, you need to use HAVING operator.<br>
`SELECT category,count(productID)`<br>
`FROM ....`<br>
`WHERE ...`<br>
`GROUP BY category`<br>
`HAVING category="tech" and count(productID)>4;`<br>

So, we can have to new clause. Group By clause and Having Clause. We can manage this situation with same-name methods.

`public ResultSet getCategoryWithOneProduct(String columns, String tables, String clause,String group,String having){`<br>
`table.select(columns);`<br>
`table.join(tables,clause);`<br>
`table.group(group);`<br>
`table.having(having);`<br>
`return table.fetch();`<br>
`}`<br>