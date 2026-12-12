
<img width="554" height="323" alt="Tables 4 validated" src="https://github.com/user-attachments/assets/0841678a-86fd-498a-abfd-61482fe2edea" /># Luxestay_hotel_capstone
Capstone: Luxestay_Hotel


Names: CYUZUZO Arlene
SID: 20252SEN280
Project Name: Luxestay Hotel

## Creating a Pluggable Database(PDB)

I used this codes:

CREATE PLUGGABLE DATABASE mon_20252sen280_arlene_luxe_db
  ADMIN USER pdb_seed_admin IDENTIFIED BY "TempAdm#2026"
  FILE_NAME_CONVERT = (
    'C:\ORACLE_21C\ORADATA\ORCL\PDBSEED\',
    'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\'
  );
  
  ALTER PLUGGABLE DATABASE mon_20252sen280_arlene_luxe_db OPEN;

ALTER PLUGGABLE DATABASE mon_20252sen280_arlene_luxe_db SAVE STATE;

This shows container name as the proof that PDB is created:

<img width="479" height="404" alt="Proof of Admincreation" src="https://github.com/user-attachments/assets/c4bf7666-ced7-4341-8dbe-c848320ade33" />


## Creating the PDB admin user 


I used this codes:

ALTER SESSION SET CONTAINER = mon_20252sen280_arlene_luxe_db;

SHOW CON_NAME;

CREATE USER arlene_admin IDENTIFIED BY "arlene";

GRANT DBA TO arlene_admin;
GRANT CREATE SESSION TO arlene_admin;

SELECT username, account_status
FROM dba_users
WHERE username = 'ARLENE_ADMIN';

The output got is:


<img width="767" height="408" alt="Admin Created" src="https://github.com/user-attachments/assets/b317dd88-47dd-43ee-b1bf-384320ced1e7" />

After creating the Admin user I tested it by connecting as the Admin user in my PDB the output I got is:

<img width="573" height="373" alt="Admin tested" src="https://github.com/user-attachments/assets/5f51ed2e-8213-4a23-a55e-eda0212209f6" />


 ## Configuring tablespaces 

 The codes used for this task are;

 ALTER SESSION SET CONTAINER = mon_20252sen280_arlene_luxe_db;

-- Data tablespace: starts at 100M, grows by 10M, max 1G
CREATE TABLESPACE luxe_data
  DATAFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_DATA01.DBF'
  SIZE 100M
  AUTOEXTEND ON NEXT 10M MAXSIZE 1G;

-- Index tablespace: starts at 50M, grows by 10M, max 500M
CREATE TABLESPACE luxe_idx
  DATAFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_IDX01.DBF'
  SIZE 50M
  AUTOEXTEND ON NEXT 10M MAXSIZE 500M;

-- Temporary tablespace: starts at 50M, grows by 10M, max 500M
CREATE TEMPORARY TABLESPACE luxe_temp
  TEMPFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_TEMP01.DBF'
  SIZE 50M
  AUTOEXTEND ON NEXT 10M MAXSIZE 500M;

-- Set the admin user's defaults and quotas
ALTER USER arlene_admin
  DEFAULT TABLESPACE luxe_data
  TEMPORARY TABLESPACE luxe_temp
  QUOTA UNLIMITED ON luxe_data
  QUOTA UNLIMITED ON luxe_idx;

 The output got is:

 <img width="443" height="395" alt="Configure tablespace" src="https://github.com/user-attachments/assets/b795c849-95f8-4893-bac2-f35d29dec663" />


## Archive logging

Firstly we  Check the current archive log mode

We used this codes:
SELECT name, log_mode FROM v$database;
ARCHIVE LOG LIST;

The output got is :


<img width="469" height="395" alt="No archive mode" src="https://github.com/user-attachments/assets/adbfad1b-159d-4d62-a944-f7d7df20e3b5" />

We can ask ourselves WHY ARCHIVE LOGGING CANNOT BE ENABLED FOR A SINGLE PDB:
All PDBs in a container share one instance, one set of redo logs and the same control files. Redo is generated and archived for the whole CDB, so the log mode is a CDB-level property. Changing it requires the instance to be in MOUNT state, which means restarting the entire CDB and every PDB inside it.

Secondly I tryied to enable archivelog
I used this codes:

SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
ALTER PLUGGABLE DATABASE ALL OPEN;

And to Verify I used this:

SELECT name, log_mode FROM v$database;
ARCHIVE LOG LIST;

The Output got:

<img width="440" height="510" alt="Archive log Activated" src="https://github.com/user-attachments/assets/073fcd40-2953-4f49-a099-b73fbd0640dc" />

The path used:

<img width="481" height="398" alt="Path" src="https://github.com/user-attachments/assets/459b1f0d-2bd1-4165-ad2f-d9c0ed1d2f38" />


## Enterprise Manager Express 

I have set the port inside my PDB using this codes:

ALTER SESSION SET CONTAINER = mon_20252sen280_arlene_luxe_db;
SHOW CON_NAME;

EXEC DBMS_XDB_CONFIG.SETHTTPSPORT(5580);

SELECT DBMS_XDB_CONFIG.GETHTTPSPORT AS https_port FROM dual;


 I got this outout:

 <img width="478" height="421" alt="PORT" src="https://github.com/user-attachments/assets/6debfec2-2b35-4882-9b95-73631eac217d" />
<img width="479" height="420" alt="pdb name and port" src="https://github.com/user-attachments/assets/c2720892-154c-4129-97be-0116cce5f0a8" />


After I opened my browser using this link: https://localhost:5580/em
Entered my names and password which are : arlene_admin / arlene  As setted Earlier
and I got to the EM Expert as shown in the picture below:

<img width="959" height="479" alt="OEM Dashboard" src="https://github.com/user-attachments/assets/c1d791b8-14a0-45b8-a745-13120557adc8" />



After I checked the tablespaces page and got this results:

<img width="958" height="421" alt="OEM Tablespaces" src="https://github.com/user-attachments/assets/be2ad77c-1639-42b9-b6ba-e087f9986131" />



## Phrase IV - Tables , Data loading and validation

## The ERD Diagram used and source file used

The ERD used is :

<img width="2380" height="1610" alt="erd" src="https://github.com/user-attachments/assets/b8546f33-e845-4ddb-90a7-ae397f642aee" />

And the Data dictionary used is :

[Data Dictionary.docx](https://github.com/user-attachments/files/36269718/Data.Dictionary.docx)

## Constraints , Index and Views

Firstly the tables were created successfully and then we made constraints this codes:

COLUMN constraint_name FORMAT A48
COLUMN table_name FORMAT A22
SELECT constraint_name, constraint_type, table_name, status, validated
FROM user_constraints
ORDER BY table_name, constraint_type, constraint_name;

bellow where the output :
<img width="628" height="319" alt="Tables 2 validated" src="https://github.com/user-attachments/assets/6448b722-8b5c-4189-b34b-3cc3b10eaf36" />

<img width="956" height="490" alt="Tables 1 Enabled" src="https://github.com/user-attachments/assets/a6084aa8-3972-42ea-945d-0417cc7b5392" />

<img width="599" height="322" alt="Tables 3 validated" src="https://github.com/user-attachments/assets/17f3a0a9-df07-4c3e-ad0d-a219ea74eae4" />

<img width="554" height="323" alt="Tables 4 validated" src="https://github.com/user-attachments/assets/f2f0e5db-82d5-4c14-8c39-b8dcd5244360" />

<img width="541" height="328" alt="Tables 5 validated" src="https://github.com/user-attachments/assets/bc5113dd-3222-4891-a5af-e3c64b98131f" />

<img width="764" height="323" alt="Tables 7 Enabled" src="https://github.com/user-attachments/assets/cd216bf4-ddc9-4475-bf93-6707233379e8" />

<img width="566" height="320" alt="Tables 6 Validated" src="https://github.com/user-attachments/assets/551e7dde-b9d2-45be-87b7-2937e0740949" />

Now we see if we have any constraints which has system given names by using this codes :

SELECT table_name, constraint_name FROM user_constraints WHERE constraint_name LIKE 'SYS\_C%' ESCAPE '\';

The output where :

<img width="347" height="133" alt="no unnonymous tables" src="https://github.com/user-attachments/assets/c9a04abc-eca5-43c2-a523-e08dbbe182d6" />


## Index 

Expect Index:

<img width="769" height="407" alt="Expect Index" src="https://github.com/user-attachments/assets/951c3cae-4f30-48dd-9bea-c42e172ccfe0" />

 Expect tables :

 <img width="770" height="409" alt="Expecte tables" src="https://github.com/user-attachments/assets/f19076ce-e4b0-400c-9db4-8831ae22bba3" />

Index list :

<img width="770" height="405" alt="Index list" src="https://github.com/user-attachments/assets/78ca0b6e-5b8e-45d5-9fc0-ebf0736bec0f" />

 ## Views 

The Booking details are seen using this codes :

SELECT * FROM vw_booking_details ORDER BY booking_id FETCH FIRST 10 ROWS ONLY;

The Output were:

<img width="947" height="403" alt="Booking details 1" src="https://github.com/user-attachments/assets/aa0ebce8-2601-49af-83ce-afc646b8ffe1" />

<img width="941" height="407" alt="Booking details 2" src="https://github.com/user-attachments/assets/f4f992d6-5094-47b5-9c5e-a090193c6625" />

To see monthly revenue we used this codes:

SELECT * FROM vw_monthly_revenue ORDER BY hotel_name, calendar_year, month_number FETCH FIRST 15 ROWS ONLY;

The output were:

<img width="951" height="408" alt="Monthly revenue" src="https://github.com/user-attachments/assets/0a0b5bc1-60b6-468a-b83f-980a5d2eabf6" />

The Booking overview:

SELECT * FROM vw_booking_overview_ro ORDER BY booking_id FETCH FIRST 10 ROWS ONLY

The output:


<img width="951" height="356" alt="Booking overview" src="https://github.com/user-attachments/assets/905b6402-cd54-4e58-9620-829389959f6b" />


