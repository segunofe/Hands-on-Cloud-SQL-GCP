# Hands-on-Cloud-SQL-GCP

Step 1: Create a VM 

Step 2: Create a Cloud SQl server

Step 3: Connect via ssh to your vm

Step 4: Install mysql client

Step 5: Connect to Cloud sql server 

Step 6: Create a database in th

Step 7: Create table inside the database 

Step 8: Add registers (data) inside the table

Step 9: Query the data


Additional Commands:
- Create an GCE VM instance

- Access the VM via SSH

- Install MySQL Client

sudo apt-get update

sudo apt-get install default-mysql-client

- Perform a remote connection to Cloud SQL database from VM:

mysql --host=<PRIVATE_CLOUD_SQL_IP> --user=root --password=admin12345 


Create Database | Create Table | Insert rows | Query the table

MySQL>

CREATE DATABASE db_students;

show databases;

use db_students;

CREATE TABLE newstudents(\
code int(4) AUTO_INCREMENT,
name varchar(50) NOT NULL,
cohort varchar(30),
PRIMARY KEY (code));

show tables;

INSERT INTO newstudents (code,name,cohort) VALUES (1,"Taiwo J","2025");

INSERT INTO newstudents (code,name,cohort) VALUES (2,"Tom K","2024");

INSERT INTO newstudents (code,name,cohort) VALUES (3,"David S","2025");

INSERT INTO newstudents (code,name,cohort) VALUES (4,"Vivek K","2025");

select * from newstudents;

SELECT name FROM newstudents WHERE cohort LIKE '2025';


drop database db_students;

