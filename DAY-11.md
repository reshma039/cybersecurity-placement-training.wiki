# DAY 11
## SQL table creation in mysql workbench

STEP 1: Open the MySQL workbench and create a connection.

![image](https://github.com/user-attachments/assets/797e86be-ad6d-4604-9289-ccee0ed53156)

STEP 2: Create a database by a name. eg: create database students;

![image](https://github.com/user-attachments/assets/b30d6453-d969-4a51-9249-ac8ba73f6d02)

STEP 3: Using the command show we can see the created database.
eg: show databases;

![image](https://github.com/user-attachments/assets/ba492869-1799-4f3c-80fd-ac3a819b9aba)

STEP 4:Using the created database we are going to create the table in the database. so we are using the command use.
eg: use students; 

![image](https://github.com/user-attachments/assets/82f881d1-7e59-448f-aab9-e87ea4ff6ced)

STEP 5: Create the table name, into the table we are going to insert the data such as id, email, bio, and country.
eg: create table biodata(
id int primary key  auto_increment,
email varchar(255) not null unique,
bio text,
country varchar(255)
);

mention the primary id in the id in which the id should be in the form of unique value.
email and country as varchar in which variable and character and should be in the 255 letters.

![image](https://github.com/user-attachments/assets/d3d7af17-93ba-4148-b1cf-a83f9d2176b9)

STEP 6: insert the values such as id, email, bio and country into the table.
eg:insert into biodata (email,bio,country) values(
'reshmabcy@rathinam.in',
'bsc cs with cy',
'udt'
);

![image](https://github.com/user-attachments/assets/840335db-8a8f-4306-b7ae-c67d97ba485f)

STEP 7:select the table to view the table.
eg: select * from biodata;

![image](https://github.com/user-attachments/assets/7f1e30ce-a157-4249-9b32-3eda757ddd17)

STEP 8: To add more students in the table use the command insert.
eg: insert into biodata (email,bio,country) values....

![image](https://github.com/user-attachments/assets/cea5f561-db5f-456f-85ec-1515f034f0d6)

STEP 9: To select the id and email only use - select id,email from biodata;

![image](https://github.com/user-attachments/assets/65268a96-df34-4e48-a258-98a2860a754d)

STEP 10: To select the 2 student detail in the table.
eg:  select email,id from biodata limit 2;

![image](https://github.com/user-attachments/assets/ba281b7e-1dc1-4b9f-b9f4-256cb9dea948)

STEP 11: To select the students in ascending order in the table.
eg: select id,email from biodata order by id asc;

![image](https://github.com/user-attachments/assets/39e0a877-867f-41c0-9a65-1c079b8f82f0)

STEP 12:To select the students in descending order in the table.
eg: select id,email from biodata order by id desc;

![image](https://github.com/user-attachments/assets/e79b0969-1773-4fa7-bfb9-2bba12b04580)

STEP 13: To select the specific place use:
eg:select id,email from biodata where country='Tamilnadu, cbe';

![image](https://github.com/user-attachments/assets/e9772e5d-a0ee-4a2b-9dfc-42a905277890)

STEP 14: TO select email and id where id >1 and <=1.
eg: select id,email from biodata where id>1;

![image](https://github.com/user-attachments/assets/6ea0635c-d135-4341-9be5-4e6db87997ec)

    select id,email from biodata where id<=1;

![image](https://github.com/user-attachments/assets/d1534ef7-edb2-4195-bfe8-a1c3c8b047a8)


