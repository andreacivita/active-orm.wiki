Selecting data from table is easy and fast to learn. We have to introduce some operands of SQL.

**SELECT** => This operands help you to set which column take from Table. If you want to take all columns, you just use *.

**FROM** => This operands set which table should be used for taking data.

**WHERE** => This operands set conditions on result obtained (es. name is equal to 'Mary')

N.B: We will create methods in ProductModel for each case. Furthermore, FROM operators is included by select() method.

So, if we want to select all data from a table, without specifying columns or condition, we can use select() method

`public ResultSet getAllProduct(){`<br>
`table.select();`<br>
`ResultSet result = table.fetch();`<br>
`return result;`<br>
`}`<br>

If we want to put a condition in select, just add where() method:<br>

`public ResultSet getSomeProduct(String condition){`<br>
`table.select();`<br>
`table.where(condition);`<br>
`ResultSet result = table.fetch();`<br>
`return result;`<br>
`}`<br>


If we want to take some columns from all product, just set params in select():<br>

`public ResultSet getAllProduct(String columns){`<br>
`table.select(columns);`<br>
`ResultSet result = table.fetch();`<br>
`return result;`<br>
`}`<br>

If we want to take some columns from product that meet conditions, just add where() method.

N.B: The procedure is equal to getSomeProduct, so i don't repeat it.


That's all. Simple and quick