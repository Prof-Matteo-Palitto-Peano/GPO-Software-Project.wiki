## Data Base
```sql
CREATE DATABASE TEST;
```
## creo la tabella 
```sql
create table Employees
   (
      id int not null UNIQUE,
      age int not null,
      first varchar (255),
      last varchar (255),
      PRIMARY KEY (id)
   );
```
## Inserisco alcuni impiegati
```sql
INSERT INTO Employees VALUES (100, 18, 'Zara', 'Ali');
INSERT INTO Employees VALUES (101, 25, 'Mahnaz', 'Fatma');
INSERT INTO Employees VALUES (102, 30, 'Zaid', 'Khan');
INSERT INTO Employees VALUES (103, 28, 'Sumit', 'Mittal');
```