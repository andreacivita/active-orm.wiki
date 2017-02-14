You can perform all database operation with DbTable class. 

But sometimes, you could need more abstaction from database. In this case, we can use Row object.

Fetching data from database will produce a ResultSet. The big disadvantage of ResultSet is the getting column data.

For example, we suppose that our record has this schema:

`productID   | int `<br>

`productName | varchar`

So, if we want to get from this ResultSet, we have to use this code 

`ResultSet rs = somecode;`<br>
`while (rs.next()) {`<br>
      `    int productID = rs.getInt("productID");`<br>
     `     String productName = rs.getString("productName");`<br>
    `             }`<br>
   `} catch (Exception e ) {`<br>
       `System.out.println(e);`<br>
       `}`<br>

This has many disadvantages:
1) we have to use a try catch every time we want to get data.
2) we have to provide type of data we want to get (getInt, getString)
3) we have to provide column name we want to get.

The 2nd and 3rd disadvantages are very effective if we have to manage a record composed by a big number of columns. In this case, we will waste time and code.

### So, how can Active ORM help me?

Active ORM provides you Row object. This object represent the table's row, and must be declared in this way:

`public class ProductRow extends Row {` <br>
`int productID;` <br>
`String productName;` <br>
`}`<br>
We also define Row's dbtable and what is primary key.
`public ProductRow(){`<br>
`dbtable = new ProductTable();`<br>
`primary = "productID";`<br>
`}`<br>

We must declare all row's columns. If we don't, we couln't manage data contained.

So, once we have declared our row, we can populate it in a very simple way, using populate() method.

`ResultSet rs = somecode();`<br>
`ProductRow product1 = new ProductRow()`<br>
`product1.populate(rs);`<br>

N.B. Populate() works only with 1 Result! If you need to populate more rows, you have to create an array of rows.
N.B. Populate() require a ResultSet. See javadoc for more information

Once we have populated our row, we can access to data stored in calling row.attrib.

E.g.

`product1.productName;`<br>

N.B: applying into your class information hiding for better code!

### Saving and Deleting Rows

#### Saving 

If we have edited our row, we can save directly into db, skipping all update method from dbtable.

We have only to use save() method.

`product1.save();`<br>

N.B. save() will insert a new row, if it doesn't yet exist into db. If row is stored into db, it will update data.

#### Deleting

In the same way, if we want to delete our row, we can use destroy() method, skipping deleting method from dbtable.

So

`product1.destroy()`<br>

### Other operations

We encourage to use always rows object for managing data (with DbTable). So, if we want to insert new data or update existing data with DbTable method, we have to convert row into a string or hashmap (string for insert, hashmap for update)

So, we can use valueToString() or valueToMap() method for this operations. Read JavaDoc for more informations.