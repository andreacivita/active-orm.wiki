Installing Active ORM is very simple and fast! You need to add Active ORM.jar as project Library.<br>
You can follow these tutorial to import Active ORM as library:<br>
1. [Eclipse](http://stackoverflow.com/questions/3280353/how-to-import-a-jar-in-eclipse) <br>
2. [NetBeans](http://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans) <br>
3. [Intellij IDEA](http://stackoverflow.com/questions/7065402/how-to-add-external-library-in-intellij-idea) <br>

N.B: You need to include JDBC of your DBMS in the same way.<br>
Once you have imported Active ORM as library, you have to set Connection information (url, username and password).<br>

Configure connection info is very simple, and you need to use DbInfo Object:

`DbInfo.DBMS="your-dbms";`*<br>
`DbInfo.URL="your-url";`<br>
`DbInfo.USER="Database-username";`<br>
`DbInfo.PASSWORD="Database-password";`<br>

Done this, Active ORM is now ready to work with your project. You can also enable debug message which show if connection & disconnection has been done right. Just set:

`Active-ORM.DEVELOPMENT_MODE=true;`<br>

*DBMS must be provided in these form: 

1)`mysql`<br>
2)`sqlite`<br>
3)`postgresql`<br>
