Welcome to the BDP-icp5 wiki!

(1)

Using scoop for importing and exporting tables from mySQL to HDFS 

To create a table in mySQL start mySQL in terminal by following command :  

sudo service mysqld start

start mysql terminal with this command : mysql-u root -pcloudera


![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-1.png)

create a database db1 with the command : create database db1;

Command to use the db1 database : use db1;

create a table in mySQL : create table comp(emp_id INT NOT NULL AUTO_INCREMENT,emp_name VARCHAR(100),emp_sal INT,PRIMARY KEY(emp_id));

insert into comp values(1,"name",value),(2,"name",value),(3,"name",value),(4,"name",value);

To view the table : select * from comp;
 
![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-2.png)

To import table to hdfs from mySQL : sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table comp --m 1

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-3.png)

To see the imported table in hdfs : hadoop fs -ls comp/

hadoop fs -cat comp/part-m-00000

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-4.png)

Same table in hdfs

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-5.png)

Importing table into hdfs :
sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table comp --m 1 --target-dir queryresult

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-6.png)

To view table in query result : hadoop fs -cat queryresult/part-m-00000

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-7.png)

Exporting table from hdfs to mySQL : sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employees --export-dir queryresult/part-m-00000

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-8.png)

To view the exported table from hdfs to mySQL : select * from employees;

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/1-9.png)

(2)


Creating Hive table using HQL 

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/2-1.png)

Table in Hive 

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/2-2.png)

Create a table in mySQL and import the content from hive to mySQL

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/2-3.png)

Exporting to mySQl : sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table empNew --export-dir /user/hive/warehouse/employees -m 1

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/2-5.png)

Data in mySQL 

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/2-6.png)

(3)

Creating a table in hive

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/3-1.png)

Loading the table with data

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/3-2.png)

Creating table in mySQL

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/3-3.png)

Table data in hive

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/3-4.png)

Table created in mySQL

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/3-5.png)

Queries on hive to get months whose dividend is less than 0.5

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/icp5-31.png)

query on hive to get word count of the months

![](https://github.com/sowmyareddy14/BDP-icp5/blob/master/documentation/icp532.png)








