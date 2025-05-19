# Group project
## Short description
Project is a console application for controlling work process of company that execute helicopter flies
Used technologies:
- java 21
- maven
- sqlite3
- lombok
- hikari
  
Links to main sections:
- [Individual part](#individual-diagrams)
- [Glossary](#glossary)
- [Functional requirements](#functional-requirements)
- [Specification](#specification)
- [Data schema](#data)

## Individual diagrams
[Lazovik Ignat](https://miro.com/app/board/uXjVIAUY9p4=/)

## Glossary
|Word|Description|
|--------|-----------------|
|User|Human that runs an app|
|User role|Role of user in company(pilot or admin)|
|Flight|Executed flight order|
|Auth|Users process of loging in|

## Functional requirements
First user have to log in system. Then there some available commands. For pilot these are commands for getting individual informattion. And for Admin getting general info and adding data. Program runs while user not input /out command.
[Use case diagram](https://drive.google.com/file/d/1fqSgGmPrjWggFSAxPaoPgHyvxJGmTEaH/view?usp=sharing)

## Specification
Specification fully demonstrated by next diagrams:
- [Class diagram](https://drive.google.com/file/d/1ucsO94ZkzsYSwMflSGBZczxO3DsBY5Zm/view?usp=sharing)
- [App activity](https://drive.google.com/file/d/1VElQ_LxcWi22jOZ6dYLbp4N54STi-32T/view?usp=sharing)
- [Auth activity](https://drive.google.com/file/d/1Ir91kc9_gKz-ugp0t4vpgGyn2ZgD_r3v/view?usp=sharing)
- [Components](https://drive.google.com/file/d/1OFxnewirGbXsRRrQRrJMYHqQzx7-aqQa/view?usp=sharing)
- [Sequence](https://drive.google.com/file/d/1yy8KOMtzr4d7qDDsKQMS4hT2NxOZJ1St/view?usp=sharing)
- [Deploy](https://drive.google.com/file/d/1pAH4tAiU5JSyLztKqkBJmo_L6lfTSTQm/view?usp=sharing)

## Data
For storaging data used sqlite3 and flightDb.sqlite
[Visualisation](https://drive.google.com/file/d/1lxtKw0FozZkAxPmjEHYeOWL8zqeF5Gge/view?usp=sharing)
``` SQL
CREATE TABLE auth (
    id integer NOT NULL CONSTRAINT auth_pk PRIMARY KEY AUTOINCREMENT,
    login varchar(20) NOT NULL,
    password varchar(20) NOT NULL,
    role varchar(10) check (role in (‘admin’, ‘pilot’)),
    pilot_id integer,
    CONSTRAINT auth_ak_1 UNIQUE (login),
    CONSTRAINT auth_pilot FOREIGN KEY (pilot_id)
    REFERENCES pilot (id)
);

CREATE TABLE flight (
    id integer NOT NULL CONSTRAINT flight_pk PRIMARY KEY AUTOINCREMENT,
    date date NOT NULL,
    helicopter_id integer NOT NULL,
    code varchar(20) NOT NULL CHECK (code IN ('usual', 'special')),
    good_weight real NOT NULL,
    passangers integer NOT NULL,
    flight_hours real NOT NULL,
    price real NOT NULL,
    CONSTRAINT fly_helicopter FOREIGN KEY (helicopter_id)
    REFERENCES helicopter (id)
);

CREATE TABLE helicopter (
    id integer NOT NULL CONSTRAINT helicopter_pk PRIMARY KEY AUTOINCREMENT,
    seria_num varchar(20) NOT NULL,
    mark varchar(20) NOT NULL,
    creation_date date NOT NULL,
    max_weight real NOT NULL,
    repair_date date NOT NULL,
    hours_before_repair integer NOT NULL,
    CONSTRAINT seria UNIQUE (seria_num)
);

CREATE TABLE pilot (
    id integer NOT NULL CONSTRAINT pilot_pk PRIMARY KEY AUTOINCREMENT,
    tabel_num varchar(20) NOT NULL,
    last_name varchar(20) NOT NULL,
    position varchar(20) NOT NULL,
    experience integer NOT NULL,
    addres varchar(50) NOT NULL,
    birth_year integer NOT NULL,
    helicopter_id integer NOT NULL,
    CONSTRAINT tabel UNIQUE (tabel_num),
    CONSTRAINT pilot_helicopter FOREIGN KEY (helicopter_id)
    REFERENCES helicopter (id)
);
```