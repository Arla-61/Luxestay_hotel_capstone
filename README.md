# Luxestay_hotel_capstone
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


  
