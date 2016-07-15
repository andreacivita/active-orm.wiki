In standard SQL, we can insert data with this instruction:<br>
`INSERT INTO table VALUES('value1','value2',...,'valueN');`

Active ORM provide you insert() method, that request you some values to insert into DB. This string is composed with all values separated by commas => E.g: 'value1','value2',...,'valueN';<br> We will call this string data-string.

You can also use valueToString() method to create this data-string. This method needs an Object and return the data-string.<br>
N.B: ValueToString will take ALL values into Objects properties, and separate values with comma.
<br> So, it's very important that order of proprierties is the same of DB-Table columns.


We will create insert method in ProductModel (that we created [here](https://github.com/andreacivita/Active ORM/wiki/Creating-DbTable-class))

We need only to define public method to insert data, that will use Active ORM methods. So: <br> <br>
`public void insertProduct(ProductObject obj){` <br>
`String data = valueToString(obj);` <br>
`table.insert(data);` <br>
`table.execute();` <br>
`}` <br>

That's all. No knowledge of sql, no need to follow cumbersome Java mechanisms. And, we can reuse this method everytime we want, we only need to provide different data.
