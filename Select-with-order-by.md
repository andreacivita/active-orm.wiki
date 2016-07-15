Sometimes, we need to order our data. In sql, it is possible with ORDER BY operator

Is very simple to use into Active ORM methods.

`public ResultSet getAllOrdinatedProducts(String condition){`<br>
`table.select();`<br>
`table.order(condition);`<br>
`return table.fetch();`<br>
`}`<br>

That's all.
