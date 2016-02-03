**Setting up the db file**

* create a directory under your vm called sqlite

* Go into the directory

* type "sqlite3 nameofdb.db"

* "create table nameOfTable(int a, b string)"   #this creates a table that accepts a int and a string

* use .schema to look at tables

* to insert use "insert into nameOfTable(a,b) values(3, "hello");"

* To select "select * from first;"

* To quit use ".quit"

[SQLite documentation website](https://www.sqlite.org/docs.html)


**To store the dbfile to the project directory**

NAME – The name of your database. If you’re using SQLite, the database will be a file on your computer; in that case, NAME should be the full absolute path, including filename, of that file. The default value, os.path.join(BASE_DIR, 'db.sqlite3'), will store the file in your project directory.