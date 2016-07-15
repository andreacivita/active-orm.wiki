Taking data from more than one table is more difficult and request a little knowledge of SQL. That's is needed because we have to join tables. Otherwise, we will get wrong data.

Join tables is very simple and require a columns with same values into all tables.
For example, we know that product table is composed in this way:

PRODUCT (**productID**, name, price, <ins>categoryID</ins>)

And category table is composed in this way:

CATEGORY (**categoryID**, description);

We can see that categoryID is repeated in product and category, and we can use this for make the join operation.

SQL instruction will be like this:

SELECT * FROM product JOIN category ON product.categoryID=category.categoryID;

product JOIN category is our tables that we want to use, while product.categoryID=category.categoryID is our Join condition (or join clause)<br>

So, it's very simple to create this query with Active ORM

`public ResultSet getProductsWithCategory(String tables,String joinclause){`<br>
`table.select();`<br> 
`table.join('table','joinclause');`<br>
`return table.fetch();`<br>
`}`<br>

If we want to select only some columns, we code method in this way:<br>
`public ResultSet getProductsWithCategory(String columns,String tables, String joinclause){`<br>
`table.select(columns);`<br>
`table.join('table','joinclause');`<br>
`return table.fetch();`<br>
`}`<br>

And, if we want to put condition on result, just add where clause:<br>
`public ResultSet getSomeProductsWithCategory(String tables, String joinclause,String condition){`<br>
`table.select();`<br>
`table.join('table','joinclause');`<br>
`table.where(condition);`<br>
`return table.fetch();`<br>
`}`<br>

With Active ORM is not possible to make join in where clause. We encourage to learn how to make join with join clause