Active ORM is an Object-Relational mapper, that is a program that helps you to manage relational system as object.

Wikipedia define ORM as
> Object-relational mapping (ORM, O/RM, and O/R mapping tool) in computer science is a programming technique for converting data between incompatible type systems in object-oriented programming languages. This creates, in effect, a "virtual object database" that can be used from within the programming language.

Active ORM helps you in creation of DbTable Object, that is an object that represent a database Table (in relational model).

Create this object is very simple. You need only to create an object (with same name of table represented) that extends DbTable object. For example, we now suppose to create an Object linked to Table "products"

`public class Product extends DbTable {`

Active ORM now needs the table name for using it in queries. So, into constructor method we will set 'name' attributes with table's name.

`public Product(){`<br>
` name="product";` <br>
` primary="productID";` <br>
` sql="";` <br>
`}`

In this way, we created an Object that is linked to Table in DB. We have set name with table and primary key names and we have initialized sql attribute. sql is the String attribute that will contains query in all operations.

This is all configuration needed to Active ORM to work with your tables. Now we only should create a Model Object that will use this Db-table. We suppose to call it ProductModel. So: <br>

`public class ProductModel {`<br>
` Product table;` <br><br>
Now we must instantiate Db-Table into constructor:<br><br>
`public ProductModel(){`<br>
` table= new Product();`<br>
`}`
<br><br>
And now, we are finally ready to operate on this table.
