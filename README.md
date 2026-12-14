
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



## Phrase IV - Tables , Data loading and validation

## The ERD Diagram used and source file used

The ERD used is :

<img width="2380" height="1610" alt="erd" src="https://github.com/user-attachments/assets/b8546f33-e845-4ddb-90a7-ae397f642aee" />

And the Data dictionary used is :

[Data Dictionary.docx](https://github.com/user-attachments/files/36297219/Data.Dictionary.docx)



We used a sample of 1000 raw Data which is:


[hotel_bookings_sample.csv](https://github.com/user-attachments/files/36291481/hotel_bookings_sample.csv)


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

## Staging loads


I have to first show the imported data before any staging loads:

<img width="671" height="502" alt="Proof of imported data" src="https://github.com/user-attachments/assets/c770a8de-8ff3-431a-81d5-8fb4650f817f" />


Creating staging rows I got this:



<img width="472" height="210" alt="Staging rows" src="https://github.com/user-attachments/assets/fe09a796-2f65-4969-9476-654a130fabfb" />


After Trim we had this rows:



<img width="479" height="293" alt="proof of row after trim" src="https://github.com/user-attachments/assets/04c14007-d7cf-4bfe-863d-861cf17247f6" />



All rollback:



<img width="499" height="358" alt="Proof of all rollback" src="https://github.com/user-attachments/assets/a5eb0891-b3dc-4591-9634-7a09e1077572" />





Count of booking and Staging tables:


<img width="476" height="379" alt="Proof of count of booking and others" src="https://github.com/user-attachments/assets/ea0110f3-9d04-44ce-9f54-162ae264e2f1" />



Staging VS Other tables:



<img width="473" height="356" alt="Proof of staging vs tables" src="https://github.com/user-attachments/assets/c9420ded-b63c-495a-a808-c7367d46c2f7" />



All Tables with staging:



<img width="790" height="398" alt="Row counts" src="https://github.com/user-attachments/assets/c4277c4a-bd05-4a09-924b-6ebf3eab9e69" />




Joins works:



<img width="497" height="400" alt="Joins works" src="https://github.com/user-attachments/assets/966b369c-514b-4a83-a98c-708515f832b3" />


Junction table to both parents:


<img width="510" height="355" alt="Junction table to both parents" src="https://github.com/user-attachments/assets/348499dd-465c-43f1-9936-dc5784313172" />



check for orphane those who don't have parents:



<img width="500" height="405" alt="Orphane check" src="https://github.com/user-attachments/assets/be1f421f-5715-4bfb-a205-84530da231f4" />


TO see The countries we have:



<img width="482" height="398" alt="Country codes" src="https://github.com/user-attachments/assets/e5a9c5e6-801a-420c-a961-3db5abf31755" />



Check for unknown countries:


<img width="490" height="376" alt="Unkown country" src="https://github.com/user-attachments/assets/4c86b07c-7edc-4244-9dc3-af7d4dba7ea0" />



Scalar subqueries:


<img width="496" height="373" alt="Scalar subquery" src="https://github.com/user-attachments/assets/a355a39f-4725-478f-9f56-794a42edea22" />



Check for Lead Time:


<img width="500" height="418" alt="Lead time " src="https://github.com/user-attachments/assets/372f44f7-2cf9-4ae9-91b8-db620bc7d5f2" />



We are going to see error that likely to occur and this will help us know if our program is able to detect error:

Error when Agent already Exist:



<img width="497" height="378" alt="Error agent already exist" src="https://github.com/user-attachments/assets/a021a7c4-3219-4bb6-aa89-70bf688024d3" />


Error of duplication:


<img width="497" height="396" alt="Error duplication already exist" src="https://github.com/user-attachments/assets/9aad0b92-44d5-4b07-aae3-a8d34c5be50c" />


Error Of FK which doesn't exist


<img width="491" height="394" alt="Error FK doesn&#39;t exist" src="https://github.com/user-attachments/assets/4693f4f0-7c51-41c5-9091-83a06560c412" />


Error of Hotel name which already exist:


<img width="499" height="382" alt="Error hotel name already exist" src="https://github.com/user-attachments/assets/df04ab6b-1d2f-4107-9f56-0d70e81daeef" />


Error of NULL of hotel name:

<img width="498" height="390" alt="Error Hotel name is null" src="https://github.com/user-attachments/assets/1052dc0c-b662-422e-abcd-72ea8bced8db" />


Error of entering negative price:


<img width="502" height="386" alt="Error -ive price" src="https://github.com/user-attachments/assets/1b37dbe1-29f9-4321-87ce-477f59404866" />



Error of Unknown Customer Type:


<img width="502" height="415" alt="Error unkown customer type" src="https://github.com/user-attachments/assets/02a676e0-2dd5-4506-8270-f26e2a267819" />




## Phase V: PL/SQL Development (design answers)

Let's First answer the Design questions Design question

### 1. Which business problem does each procedure and function solve, and why should that logic live in the database?

| Subprogram | Business problem it solves |
| --- | --- |
| `create_booking` | Records a new reservation: one `booking` row plus its three `booking_occupancy` rows (adults, children, babies), with valid lookups and dates |
| `cancel_booking` | Cancels a reservation that has not started, so it stops counting as revenue |
| `check_in_booking` | Marks the guest as arrived and confirms the room type assigned (it may differ from the one reserved) |
| `prc_adjust_adr` | Applies an approved discount to a booking's rate, within a limit, so prices are never edited freely |
| `prc_flag_no_shows` | Finds `Booked` reservations whose arrival date has passed and marks them `No-Show`, so no-shows are tracked (a problem named in the proposal) |
| `fn_total_nights` | One shared calculation of stay length, used by revenue, cost and validation |
| `fn_booking_cost` | One shared calculation of what a booking is worth (`adr` x nights), used by views and reports |
| `fn_is_valid_stay` | One shared rule for what counts as an acceptable stay |
| `fn_get_hotel_id` | Lets callers use a hotel *name* instead of knowing internal IDs |
| `fn_loyalty_tier` | Turns a guest's history into a membership level (first step of the proposal's VIP loyalty feature) |

**Why in the database:** the rules run next to the data, so every user and every future application (the Phase VII tool, a report, a script) gets the same result. The two-table insert in `create_booking` runs as one unit on the server with no network round trips, and a bug fixed once is fixed everywhere. Putting the rules in each application would let them drift apart. The constraints from Phase IV protect the data; these subprograms protect the *process*.

### 2. How will the code keep working if a column's data type or size changes?

- Parameters and variables are anchored to the columns with `%TYPE`, for example `p_adr IN booking.adr%TYPE` and `v_status_id reservation_status.status_id%TYPE`. If `adr` becomes `NUMBER(10,2)`, the code recompiles itself with the new type.
- Records use `%ROWTYPE` and cursor `%ROWTYPE`, never a list of separate variables matched by position.
- `INSERT` statements always name their columns, and no code uses `SELECT *` into variables, so adding a column does not break anything.
- No size is typed in the code (for example no `VARCHAR2(30)` for a hotel name).

### 3. Which values might change, and how are they kept out of the code?

| Value | Where it lives |
| --- | --- |
| Status names (`Booked`, `Canceled`, `No-Show`, `Checked-In`) | Constants in `pkg_luxestay_const` (`c_status_booked`, and so on) |
| Loyalty thresholds (Silver from 2, Gold from 5, Platinum from 10 earlier stays) | Constants `c_silver_min`, `c_gold_min`, `c_platinum_min` |
| Stay limits (minimum 1 night, maximum 30 nights, earliest valid date 2015-01-01) | Constants `c_min_nights`, `c_max_nights`, `c_earliest_date` |
| Maximum discount (50 percent) | Constant `c_max_discount_pct` |
| Bulk fetch size (100 rows) | Constant `c_bulk_limit` |
| Guest category names (`Adult`, `Child`, `Baby`) | Read from `guest_category`, never typed in logic |
| Hotel, segment, channel and similar names | Looked up in the lookup tables by name |

To change a rule, edit one constant and recompile; no procedure needs editing.

### 4. Which Oracle errors can each subprogram raise, and how are they turned into clear messages?

| Oracle error | Cause | Message the user sees |
| --- | --- | --- |
| `NO_DATA_FOUND` (ORA-01403) | Booking, hotel or lookup value does not exist | `-20002` *Booking 99999 was not found* or `-20004` *Unknown value 'XYZ' for hotel* |
| `DUP_VAL_ON_INDEX` (ORA-00001) | Booking number already exists | `-20006` *This booking already exists* |
| ORA-02291 (parent key not found) | A foreign key points to a missing row | `-20004` *A referenced record does not exist* |
| ORA-02290 (check violated) | For example a negative price | `-20006` *A value breaks a business rule* |
| ORA-01400 (NULL in NOT NULL) | A required parameter is NULL | `-20006` *A required value is missing* |
| `VALUE_ERROR` / ORA-01722 | Wrong data type passed | `-20006` *Invalid value supplied* |
| `TOO_MANY_ROWS` | A lookup finds two rows | `-20006` *Lookup is not unique* |

User-defined exceptions (declared in pkg_luxestay_const, raised with RAISE_APPLICATION_ERROR):

| Exception | Code | Raised when |
| --- | --- | --- |
| `e_invalid_stay` | -20001 | Dates or nights fail `fn_is_valid_stay` |
| `e_booking_not_found` | -20002 | The booking number does not exist |
| `e_invalid_status` | -20003 | The status does not allow the action (for example checking in a cancelled booking) |
| `e_unknown_lookup` | -20004 | A name has no match in a lookup table |
| `e_invalid_discount` | -20005 | Discount is below 0 or above `c_max_discount_pct` |
| `e_unexpected` | -20006 | Any other error, with the original message appended |

Every subprogram has an `EXCEPTION` block, and unexpected errors end with `ROLLBACK TO` its savepoint before the error is re-raised.

### 5. Where should each COMMIT happen?

**In the calling program, not inside the procedures.** A procedure does not know whether it is one step of a larger task. If `create_booking` committed itself, a caller who then failed on the next step could not undo it. The caller (test script or application) decides when the whole unit is complete, then runs `COMMIT` or `ROLLBACK`. Inside `create_booking` I use a `SAVEPOINT` so a failure after the booking row is inserted but before the occupancy rows are finished removes both rows. The same applies to `prc_flag_no_shows`: the caller commits after the batch.

### 6. What does each window-function result tell the business, and what decision could follow?

| # | Query | Business question | Decision it supports |
| --- | --- | --- | --- |
| 1 | `RANK() OVER (PARTITION BY year ORDER BY revenue DESC)` | Which hotel earns the most revenue each year? | Where to invest in marketing or renovation |
| 2 | `LAG(revenue) OVER (PARTITION BY hotel ORDER BY month)` | How does revenue change month over month? | Spot falling months and plan promotions |
| 3 | `SUM(bookings) OVER (PARTITION BY hotel ORDER BY month)` | What is the running total of bookings per hotel? | Track progress toward booking targets |
| 4 | `ROW_NUMBER() OVER (PARTITION BY segment ORDER BY adr DESC)` | Which are the 3 highest-priced bookings in each market segment? | Identify premium segments and VIP candidates |
| 5 | `NTILE(4) OVER (ORDER BY lead_time_days)` | How do cancellation rates differ across lead-time quartiles? | Set stricter deposit rules for long-lead bookings |

Each query will be saved with its business question as a comment and its result explained underneath.

### 7. How will I prove every object compiled without errors?

After creating the objects I will run, and screenshot with the PDB name visible:

1. `SHOW ERRORS` after each `CREATE`, which must print nothing.
2. `SELECT object_name, object_type, status FROM user_objects WHERE object_type IN ('FUNCTION','PROCEDURE','PACKAGE','PACKAGE BODY')`, where every status must be `VALID`.
3. `SELECT * FROM user_errors`, which must return **no rows**.

### 8. Naming convention, and why it matters

| Item | Convention | Example |
| --- | --- | --- |
| Procedure (standalone) | `prc_<verb>_<noun>` | `prc_flag_no_shows` |
| Function (standalone) | `fn_<what_it_returns>` | `fn_booking_cost` |
| Package | `pkg_luxestay_<area>` | `pkg_luxestay_booking` |
| Procedures and functions inside a package | `<verb>_<noun>`, no prefix | `create_booking` |
| Parameters | `p_` prefix | `p_booking_id` |
| Local variables | `v_` prefix | `v_status_id` |
| Constants | `c_` prefix | `c_max_nights` |
| Cursors | `cur_` prefix | `cur_no_show_candidates` |
| Exceptions | `e_` prefix | `e_booking_not_found` |
| Collections and records | `t_` / `r_` prefix | `t_booking_ids` |

A convention lets anyone tell at a glance whether a name is a parameter, a variable or a column, which avoids the bug where a variable has the same name as a column. It also makes the code readable for the instructor and for me when I return to it.

## Testing approach

Every procedure and function gets at least one **normal**, one **edge** and one **invalid** test. Each test is recorded in this format so expected and actual results can be compared:

| Test ID | Subprogram | Input | Expected result | Actual result | Pass? |
| --- | --- | --- | --- | --- | --- |

Edge cases sit on the rule boundaries: 1 night and 30 nights (valid) against 0 and 31 (invalid); discount 0 and 50 (valid) against -1 and 51 (invalid); a guest with exactly 2, 5 and 10 earlier stays (tier changes). Invalid tests check that each user-defined error is raised with its message. Rollback is proven by counting `booking` and `booking_occupancy` rows before and after a deliberately failing `create_booking`, which must be identical.
