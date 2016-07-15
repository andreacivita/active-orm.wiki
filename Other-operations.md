Active ORM is not a simple SQL statement constructor, but provides you simple API for counting result's rows, searching and finding data into your Table.

#### Counting result's rows

Counting rows fetched is very simple. You can use count() method, providing him a ResultSet. In your model, you should just create a new method (We will use for example ProductModel class)

`public int countProducts(ResultSet product_list){`<br>
`  return table.count(product_list);`<br>
`}`<br>

If you're trying to use DRY paradigm (Don't Repeat Yourself) you could also try to re-use other method. For example

`public int countProducts(){`<br>
` return table.count(getAllProducts());`<br>
`}  `<br>


#### Finding

Finding item by primary key is very simple in Active ORM. You need to use find() method, providing key value.

`public ResultSet findProductById(String key){`<br>
`  return table.find(key);`<br>
`}`<br>

N.B: Use finding method or using select() and where() method are the same thing!

#### Searching

You can make search on table with search() method. You must provide attribute used for search and search value

`public ResultSet searchProducts(String attrib, String search){`<br>
`  return table.search(attrib,search);`<br>
`}`<br>

#### Checking existence of record

Before finding item, you could need to check only if item exist in DB. Exist() method do this for you. Exist method will check if provided primary key exist in database.

`public boolean existProducts(String key){`<br>
`  return table.exist(key);`<br>
`}`<br>

#### Checking if table is empty

If you need to check if table is empty (0 rows contained) you could use isEmpty() method

`public boolean isProductsEmpty(){`<br>
`  return table.isEmpty();`<br>
`}`<br>
