Update operation is similar to Insert.

In Standard SQL, update operation is done with this instruction

`UPDATE table SET column1='value1', column2='value2', ..., columnX='valueX';`

However, if you try to use this instruction, you will overwrite ALL your record. This happens because we have to tell to our DB which row we should update, with WHERE operand.<br>
So, our SQL instruction should be:<br>
`UPDATE table SET column1='value1', column2='value2', ..., columnX='valueX' WHERE rowID='id';`

While insert operation require only value to insert, Update operation require also column that will take the new value provided. So, a string is not very useful in this case. 

Java has a very useful object called HashMap. HashMap is like an array, but instead of numeric index we will use a "String" index.

So, while array[2] is the second element of array, HashMap["name"] return the value that correspond to name. <br>
<strong>N.B: Syntax is wrong, is only an example!</strong> 

But, with HashMap we can provide column to edit and new value to set into DB. We can also provide an Object and use ValueToMap() method to create an HashMap from our Object.


So, let's take a look of code. Remember that we need the updated value and id of item that must be updated.

`public void updateProduct(ProductObject obj,String id){`<br>
`HashMap data = valueToMap(obj);`<br>
`table.update(data);`<br>
`table.where("productID="+id);`<br>
`table.execute();`<br>
`}`<br>

With this code, we can manage all updating operations,we just need to provide different values and ID.