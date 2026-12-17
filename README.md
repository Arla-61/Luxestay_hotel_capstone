
# Luxestay_hotel_capstone
Capstone: Luxestay_Hotel

Names: NSENGIYUMVA CYUZUZO Arlene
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

-- Data tablespace: starts at 100M, grows by 10M, max 1G --
CREATE TABLESPACE luxe_data
  DATAFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_DATA01.DBF'
  SIZE 100M
  AUTOEXTEND ON NEXT 10M MAXSIZE 1G;

-- Index tablespace: starts at 50M, grows by 10M, max 500M --
CREATE TABLESPACE luxe_idx
  DATAFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_IDX01.DBF'
  SIZE 50M
  AUTOEXTEND ON NEXT 10M MAXSIZE 500M;

-- Temporary tablespace: starts at 50M, grows by 10M, max 500M --
CREATE TEMPORARY TABLESPACE luxe_temp
  TEMPFILE 'C:\ORACLE_21C\ORADATA\ORCL\MON_20252SEN280_ARLENE_LUXE_DB\LUXE_TEMP01.DBF'
  SIZE 50M
  AUTOEXTEND ON NEXT 10M MAXSIZE 500M;

-- Set the admin user's defaults and quotas --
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

So I have  created different functions and procedure and tested if the worked using this codes:
## creating pkg_luxestay_const

I used this codes:

CREATE OR REPLACE PACKAGE pkg_luxestay_const AS

  -- Reservation status names (must match RESERVATION_STATUS.STATUS_NAME) --
  c_status_booked      CONSTANT reservation_status.status_name%TYPE := 'Booked';
  c_status_checked_in  CONSTANT reservation_status.status_name%TYPE := 'Checked-In';
  c_status_canceled    CONSTANT reservation_status.status_name%TYPE := 'Canceled';
  c_status_no_show     CONSTANT reservation_status.status_name%TYPE := 'No-Show';

  -- Loyalty tiers: minimum number of earlier stays for each level --
  c_silver_min         CONSTANT PLS_INTEGER := 2;
  c_gold_min           CONSTANT PLS_INTEGER := 5;
  c_platinum_min       CONSTANT PLS_INTEGER := 10;
  c_tier_bronze        CONSTANT VARCHAR2(10) := 'Bronze';
  c_tier_silver        CONSTANT VARCHAR2(10) := 'Silver';
  c_tier_gold          CONSTANT VARCHAR2(10) := 'Gold';
  c_tier_platinum      CONSTANT VARCHAR2(10) := 'Platinum';

  -- Stay limits --
  c_min_nights         CONSTANT PLS_INTEGER := 1;
  c_max_nights         CONSTANT PLS_INTEGER := 30;
  c_earliest_date      CONSTANT DATE        := DATE '2015-01-01';

  -- Discounts and bulk processing --
  c_max_discount_pct   CONSTANT NUMBER      := 50;
  c_bulk_limit         CONSTANT PLS_INTEGER := 100;
  
  -- Guest categories --
c_category_adult CONSTANT VARCHAR2(20) := 'Adult';
c_category_baby  CONSTANT VARCHAR2(20) := 'Baby';
c_category_child CONSTANT VARCHAR2(20) := 'Child';

  -- User-defined exceptions (raised with RAISE_APPLICATION_ERROR using the same codes) --
  e_invalid_stay       EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_invalid_stay,       -20001);
  e_booking_not_found  EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_booking_not_found,  -20002);
  e_invalid_status     EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_invalid_status,     -20003);
  e_unknown_lookup     EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_unknown_lookup,     -20004);
  e_invalid_discount   EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_invalid_discount,   -20005);
  e_unexpected         EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_unexpected,         -20006);

END pkg_luxestay_const;
/
SHOW ERRORS

The output were:


<img width="480" height="412" alt="LxSty const compiled and no error" src="https://github.com/user-attachments/assets/9679b970-d1ec-48ea-b866-9e18e2690b08" />


## creating FUNCTION fn_total_nights

I used this codes:

CREATE OR REPLACE FUNCTION fn_total_nights (
  p_weekend_nights IN booking.stays_weekend_nights%TYPE,
  p_week_nights    IN booking.stays_week_nights%TYPE
) RETURN NUMBER IS
BEGIN
  IF NVL(p_weekend_nights, 0) < 0 OR NVL(p_week_nights, 0) < 0 THEN
    RAISE_APPLICATION_ERROR(-20001, 'Number of nights cannot be negative');
  END IF;

  RETURN NVL(p_weekend_nights, 0) + NVL(p_week_nights, 0);

EXCEPTION
  WHEN pkg_luxestay_const.e_invalid_stay THEN
    RAISE;                                   
  WHEN VALUE_ERROR THEN
    RAISE_APPLICATION_ERROR(-20006, 'Invalid number of nights supplied');
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_total_nights failed: ' || SQLERRM);
END fn_total_nights;
/
SHOW ERRORS

The output were:

<img width="479" height="398" alt="Fn ttl nights complide no errors" src="https://github.com/user-attachments/assets/d593fc7f-630a-48fe-857a-14fc52cb3e2a" />


## creating FUNCTION fn_booking_cost

I used this codes:

CREATE OR REPLACE FUNCTION fn_booking_cost (
  p_booking_id IN booking.booking_id%TYPE
) RETURN NUMBER IS
  v_adr     booking.adr%TYPE;
  v_weekend booking.stays_weekend_nights%TYPE;
  v_week    booking.stays_week_nights%TYPE;
BEGIN
  SELECT adr, stays_weekend_nights, stays_week_nights
    INTO v_adr, v_weekend, v_week
    FROM booking
   WHERE booking_id = p_booking_id;

  RETURN ROUND(v_adr * fn_total_nights(v_weekend, v_week), 2);

EXCEPTION
  WHEN NO_DATA_FOUND THEN
    RAISE_APPLICATION_ERROR(-20002, 'Booking ' || p_booking_id || ' was not found');
  WHEN TOO_MANY_ROWS THEN
    RAISE_APPLICATION_ERROR(-20006, 'Booking ' || p_booking_id || ' is not unique');
  WHEN pkg_luxestay_const.e_invalid_stay THEN
    RAISE;
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_booking_cost failed: ' || SQLERRM);
END fn_booking_cost;
/
SHOW ERRORS


The output were:

<img width="476" height="416" alt="Fn book cost compliled no errors" src="https://github.com/user-attachments/assets/6772923a-59b7-4825-a30b-90e4708d41c8" />

## creating FUNCTION fn_is_valid_stay

I used this codes:

CREATE OR REPLACE FUNCTION fn_is_valid_stay (
  p_arrival_date IN DATE,
  p_nights       IN NUMBER
) RETURN VARCHAR2 IS
BEGIN
  IF p_arrival_date IS NULL OR p_nights IS NULL THEN
    RAISE_APPLICATION_ERROR(-20001, 'Arrival date and number of nights are required');
  END IF;

  IF p_nights = TRUNC(p_nights)
     AND p_nights BETWEEN pkg_luxestay_const.c_min_nights AND pkg_luxestay_const.c_max_nights
     AND p_arrival_date >= pkg_luxestay_const.c_earliest_date THEN
    RETURN 'Y';
  END IF;

  RETURN 'N';

EXCEPTION
  WHEN pkg_luxestay_const.e_invalid_stay THEN
    RAISE;
  WHEN VALUE_ERROR THEN
    RAISE_APPLICATION_ERROR(-20006, 'Invalid date or nights supplied');
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_is_valid_stay failed: ' || SQLERRM);
END fn_is_valid_stay;
/
SHOW ERRORS

The output were:

<img width="481" height="419" alt="Is valid stay compliled no errors" src="https://github.com/user-attachments/assets/364946cb-42a9-4755-a3ea-65264a299c3b" />


## creating FUNCTION fn_get_hotel_id

I used this code:

CREATE OR REPLACE FUNCTION fn_get_hotel_id (
  p_hotel_name IN hotel.hotel_name%TYPE
) RETURN hotel.hotel_id%TYPE IS
  v_hotel_id hotel.hotel_id%TYPE;
BEGIN
  SELECT hotel_id
    INTO v_hotel_id
    FROM hotel
   WHERE UPPER(hotel_name) = UPPER(TRIM(p_hotel_name));

  RETURN v_hotel_id;

EXCEPTION
  WHEN NO_DATA_FOUND THEN
    RAISE_APPLICATION_ERROR(-20004, 'Unknown value ''' || p_hotel_name || ''' for hotel');
  WHEN TOO_MANY_ROWS THEN
    RAISE_APPLICATION_ERROR(-20006, 'More than one hotel matches ''' || p_hotel_name || '''');
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_get_hotel_id failed: ' || SQLERRM);
END fn_get_hotel_id;
/
SHOW ERRORS

Thw output were:

<img width="482" height="431" alt="Get hotelID NO ERROR" src="https://github.com/user-attachments/assets/92e0119f-bb43-469e-a467-d6d28092f0bf" />



## Creating  FUNCTION fn_loyalty_tier

I used This codes:

CREATE OR REPLACE FUNCTION fn_loyalty_tier (
  p_previous_stays IN booking.previous_bookings_not_canceled%TYPE
) RETURN VARCHAR2 IS
  v_stays booking.previous_bookings_not_canceled%TYPE;
BEGIN
  IF p_previous_stays < 0 THEN
    RAISE_APPLICATION_ERROR(-20006, 'Number of previous stays cannot be negative');
  END IF;

  v_stays := NVL(p_previous_stays, 0);            

  RETURN CASE
           WHEN v_stays >= pkg_luxestay_const.c_platinum_min THEN pkg_luxestay_const.c_tier_platinum
           WHEN v_stays >= pkg_luxestay_const.c_gold_min     THEN pkg_luxestay_const.c_tier_gold
           WHEN v_stays >= pkg_luxestay_const.c_silver_min   THEN pkg_luxestay_const.c_tier_silver
           ELSE pkg_luxestay_const.c_tier_bronze
         END;

EXCEPTION
  WHEN pkg_luxestay_const.e_unexpected THEN
    RAISE;
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_loyalty_tier failed: ' || SQLERRM);
END fn_loyalty_tier;
/
SHOW ERRORS

The output were:


<img width="477" height="429" alt="Loyalty tiers compliled no error" src="https://github.com/user-attachments/assets/f391de84-1261-40a1-ae51-aff5eddd28a5" />

## I also showed the runtime by using this codes:

SHOW CON_NAME;
SELECT TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;

 The output:

 <img width="479" height="422" alt="Runtime" src="https://github.com/user-attachments/assets/44fd2ce1-0ee8-4c89-8cd2-11b9375284a5" />


## I checked for all objects using this codes:

SELECT object_name, object_type, status
FROM user_objects
WHERE object_type IN ('FUNCTION','PROCEDURE','PACKAGE','PACKAGE BODY')
ORDER BY object_type, object_name;

The output were:

<img width="478" height="425" alt="Objectname" src="https://github.com/user-attachments/assets/88ad8147-c9a9-4998-a679-eca5085c07db" />


## I also checked if there in any error:

SELECT COUNT(*) AS compile_errors FROM user_errors;

The output were

<img width="476" height="425" alt="Proof of no error" src="https://github.com/user-attachments/assets/ca2dd370-faed-4bd5-9f58-b39041be7d16" />


## Details of any error
   
SELECT name, type, line, text FROM user_errors ORDER BY name, sequence;

The output:

<img width="476" height="425" alt="Detail of any error" src="https://github.com/user-attachments/assets/a5939157-a41e-4033-9ca6-e6f8087f23e3" />


## Testing function with their rewards

SET SERVEROUTPUT ON SIZE UNLIMITED
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb_name, TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;

DECLARE
  v_pass          PLS_INTEGER := 0;
  v_fail          PLS_INTEGER := 0;
  v_actual        VARCHAR2(200);
  v_first_id      booking.booking_id%TYPE;
  v_expected_cost VARCHAR2(50);
  v_city_id       hotel.hotel_id%TYPE;

  PROCEDURE report (p_id IN VARCHAR2, p_what IN VARCHAR2, p_expected IN VARCHAR2, p_actual IN VARCHAR2) IS
  BEGIN
    IF NVL(p_expected, '~') = NVL(p_actual, '~') THEN
      v_pass := v_pass + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' PASS');
    ELSE
      v_fail := v_fail + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' FAIL');
    END IF;
  END report;
BEGIN
  -- expected values worked out independently with plain SQL (not with the functions) --
  SELECT MIN(booking_id) INTO v_first_id FROM booking;
  SELECT TO_CHAR(ROUND(adr * (stays_weekend_nights + stays_week_nights), 2))
    INTO v_expected_cost FROM booking WHERE booking_id = v_first_id;
  SELECT hotel_id INTO v_city_id FROM hotel WHERE hotel_name = 'City Hotel';

  BEGIN
    v_actual := TO_CHAR(fn_total_nights(2,3));
    report('F01','fn_total_nights(2,3): normal','5', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F01','fn_total_nights(2,3): normal','5','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_total_nights(0,0));
    report('F02','fn_total_nights(0,0): edge, zero nights','0', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F02','fn_total_nights(0,0): edge, zero nights','0','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_total_nights(NULL,3));
    report('F03','fn_total_nights(NULL,3): edge, NULL counts as 0','3', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F03','fn_total_nights(NULL,3): edge, NULL counts as 0','3','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_total_nights(-1,2));
    report('F04','fn_total_nights(-1,2): invalid, negative','ORA-20001', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F04','fn_total_nights(-1,2): invalid, negative','ORA-20001','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_booking_cost(v_first_id));
    report('F05','fn_booking_cost(first booking): normal', v_expected_cost, v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F05','fn_booking_cost(first booking): normal', v_expected_cost, 'ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_booking_cost(99999999));
    report('F06','fn_booking_cost(99999999): invalid, no such booking','ORA-20002', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F06','fn_booking_cost(99999999): invalid, no such booking','ORA-20002','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(DATE '2026-01-10', 1);
    report('F07','fn_is_valid_stay(2026-01-10, 1): edge, minimum nights','Y', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F07','fn_is_valid_stay(2026-01-10, 1): edge, minimum nights','Y','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(DATE '2026-01-10', 30);
    report('F08','fn_is_valid_stay(2026-01-10, 30): edge, maximum nights','Y', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F08','fn_is_valid_stay(2026-01-10, 30): edge, maximum nights','Y','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(DATE '2026-01-10', 0);
    report('F09','fn_is_valid_stay(2026-01-10, 0): edge, below minimum','N', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F09','fn_is_valid_stay(2026-01-10, 0): edge, below minimum','N','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(DATE '2026-01-10', 31);
    report('F10','fn_is_valid_stay(2026-01-10, 31): edge, above maximum','N', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F10','fn_is_valid_stay(2026-01-10, 31): edge, above maximum','N','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(DATE '2014-12-31', 3);
    report('F11','fn_is_valid_stay(2014-12-31, 3): edge, before earliest date','N', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F11','fn_is_valid_stay(2014-12-31, 3): edge, before earliest date','N','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_is_valid_stay(NULL, 3);
    report('F12','fn_is_valid_stay(NULL, 3): invalid, missing date','ORA-20001', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F12','fn_is_valid_stay(NULL, 3): invalid, missing date','ORA-20001','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_get_hotel_id('city hotel'));
    report('F13','fn_get_hotel_id city hotel (lower case): normal, not case-sensitive', v_city_id, v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F13','fn_get_hotel_id city hotel (lower case): normal, not case-sensitive', v_city_id, 'ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := TO_CHAR(fn_get_hotel_id('Nowhere Hotel'));
    report('F14','fn_get_hotel_id Nowhere Hotel: invalid, unknown hotel','ORA-20004', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F14','fn_get_hotel_id Nowhere Hotel: invalid, unknown hotel','ORA-20004','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(0);
    report('F15','fn_loyalty_tier(0): normal','Bronze', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F15','fn_loyalty_tier(0): normal','Bronze','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(1);
    report('F16','fn_loyalty_tier(1): edge, just below Silver','Bronze', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F16','fn_loyalty_tier(1): edge, just below Silver','Bronze','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(2);
    report('F17','fn_loyalty_tier(2): edge, Silver starts','Silver', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F17','fn_loyalty_tier(2): edge, Silver starts','Silver','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(5);
    report('F18','fn_loyalty_tier(5): edge, Gold starts','Gold', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F18','fn_loyalty_tier(5): edge, Gold starts','Gold','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(10);
    report('F19','fn_loyalty_tier(10): edge, Platinum starts','Platinum', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F19','fn_loyalty_tier(10): edge, Platinum starts','Platinum','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(NULL);
    report('F20','fn_loyalty_tier(NULL): edge, unknown history','Bronze', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F20','fn_loyalty_tier(NULL): edge, unknown history','Bronze','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_loyalty_tier(-1);
    report('F21','fn_loyalty_tier(-1): invalid, negative','ORA-20006', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('F21','fn_loyalty_tier(-1): invalid, negative','ORA-20006','ORA-' || ABS(SQLCODE));
  END;

  DBMS_OUTPUT.PUT_LINE('---------------------------------------------');
  DBMS_OUTPUT.PUT_LINE('Tests passed: ' || v_pass || '   failed: ' || v_fail);
END;
/

The output were:

<img width="765" height="434" alt="Screenshot 2026-12-14 163513" src="https://github.com/user-attachments/assets/5dcca38d-0848-4615-a89b-fcea5abb7b5e" />


## Function testing 

<img width="765" height="434" alt="Function test" src="https://github.com/user-attachments/assets/ab8c1696-7314-4c7b-83df-d7660a889018" />


## Window Function

Average ADR 

<img width="520" height="418" alt="AVG Window function ADR" src="https://github.com/user-attachments/assets/377d61f9-1044-4490-ac1a-ef0d93058154" />

Highest ADR booking each hotel

<img width="524" height="437" alt="Highest ADR booking each hotel" src="https://github.com/user-attachments/assets/dd13be84-bdeb-4812-937f-1a51f3b6d352" />

Adjusting ADR

<img width="521" height="424" alt="Adjust adr" src="https://github.com/user-attachments/assets/c5a31d12-4418-4c7e-8cb1-0bdcfea198b1" />


## Sequence of booking of each hotel

<img width="523" height="437" alt="sequence of booking of each hotel" src="https://github.com/user-attachments/assets/3ff7fd00-26aa-43d4-8be0-e9fe02005474" />

## Cumulative estimated revenue for each hotel

<img width="518" height="420" alt="Cumulative estimated revenue for each hotel" src="https://github.com/user-attachments/assets/af752b5f-c3b3-4dea-ac8d-248ba8c41d7d" />

## Booking with an Eligible status


<img width="520" height="377" alt="Booking with an eligible status" src="https://github.com/user-attachments/assets/abeb9056-befe-4fe7-bd59-7b5c3c263085" />

## Booking with neither cancel or no show


<img width="526" height="433" alt="Booking with neither cancel or no show" src="https://github.com/user-attachments/assets/4b488dbc-e262-4abf-a797-5d111c27cbbf" />

## testing

Test edge and invalid inputs

<img width="521" height="410" alt="Test edge and invalid inputs" src="https://github.com/user-attachments/assets/6edb2df0-9668-472d-a045-43c2bcf3f435" />

Test fn booking cost

<img width="524" height="410" alt="Test fn bookin cost" src="https://github.com/user-attachments/assets/71d84096-97dd-4855-9110-3d4ee709ede3" />

Test fn get hotel ID

<img width="520" height="428" alt="Test fn get hotelID" src="https://github.com/user-attachments/assets/63884964-5969-4370-afa0-7a21183c1a5c" />

Test fn total nights

<img width="521" height="436" alt="Test fn ttl nights" src="https://github.com/user-attachments/assets/cedd619e-1874-4982-84b8-418a79a8add3" />


Test fn valid stay

<img width="516" height="434" alt="test fn valid stay" src="https://github.com/user-attachments/assets/cab18a17-f762-4e92-85fd-f387bed1d6ce" />


Test prc adjust ADR

<img width="516" height="403" alt="Test prc adjust adr" src="https://github.com/user-attachments/assets/2d7ddbad-fc9c-45e8-ab33-55c716ba28da" />

## Proof of all valid function

<img width="478" height="425" alt="Objectname" src="https://github.com/user-attachments/assets/22cb255a-b606-4448-915d-d8393d2e6a18" />

<img width="680" height="323" alt="another proof 1" src="https://github.com/user-attachments/assets/957096df-f945-4e30-b5a4-055a53bb2110" />


 <img width="679" height="332" alt="Another proof 2 for fn valid" src="https://github.com/user-attachments/assets/f57f19d2-1470-4edc-a1d1-a8ffaa90f1b2" />


No compile errors

<img width="679" height="336" alt="no compile errors" src="https://github.com/user-attachments/assets/d63d8890-1eb1-4e6e-9ab0-5d67406f52c2" />


## Phase VI — Advanced Programming and Auditing 

We first created the table of holidays and audit_log and their sequences and the index using this codes:


CREATE SEQUENCE seq_holidays_id  START WITH 1 INCREMENT BY 1 NOCACHE;
CREATE SEQUENCE seq_audit_log_id START WITH 1 INCREMENT BY 1 NOCACHE;

-- Public holidays. The rule looks here to decide if a day is forbidden.---
CREATE TABLE holidays (
  holiday_id   NUMBER(10)    DEFAULT seq_holidays_id.NEXTVAL,
  holiday_date DATE          CONSTRAINT nn_holidays_holiday_date NOT NULL,
  holiday_name VARCHAR2(100) CONSTRAINT nn_holidays_holiday_name NOT NULL,
  CONSTRAINT pk_holidays PRIMARY KEY (holiday_id) USING INDEX TABLESPACE luxe_idx,
  CONSTRAINT uq_holidays_holiday_date UNIQUE (holiday_date) USING INDEX TABLESPACE luxe_idx,
  CONSTRAINT ck_holidays_holiday_date CHECK (holiday_date = TRUNC(holiday_date))   -- a date, no time part
) TABLESPACE luxe_data;

-- One row for every attempt to INSERT, UPDATE or DELETE on a protected table.
CREATE TABLE audit_log (
  audit_id     NUMBER(10)    DEFAULT seq_audit_log_id.NEXTVAL,
  db_user      VARCHAR2(128) CONSTRAINT nn_audit_log_db_user NOT NULL,
  action_time  TIMESTAMP     DEFAULT SYSTIMESTAMP CONSTRAINT nn_audit_log_action_time NOT NULL,
  table_name   VARCHAR2(128) CONSTRAINT nn_audit_log_table_name NOT NULL,
  operation    VARCHAR2(10)  CONSTRAINT nn_audit_log_operation NOT NULL,
  result       VARCHAR2(10)  CONSTRAINT nn_audit_log_result NOT NULL,
  reason       VARCHAR2(200),
  checked_day  DATE          CONSTRAINT nn_audit_log_checked_day NOT NULL,   -- the day the rule was applied (differs from action_time when the test clock is used)
  rows_affected NUMBER(10),
  CONSTRAINT pk_audit_log PRIMARY KEY (audit_id) USING INDEX TABLESPACE luxe_idx,
  CONSTRAINT ck_audit_log_operation CHECK (operation IN ('INSERT','UPDATE','DELETE')),
  CONSTRAINT ck_audit_log_result    CHECK (result IN ('ALLOWED','DENIED'))
) TABLESPACE luxe_data;

CREATE INDEX idx_audit_log_db_user     ON audit_log(db_user)     TABLESPACE luxe_idx;   -- audit queries filter by user
CREATE INDEX idx_audit_log_action_time ON audit_log(action_time) TABLESPACE luxe_idx;



And The output where this:

<img width="527" height="448" alt="Holidays, auditlog created and some sequence" src="https://github.com/user-attachments/assets/7d15a256-3833-43cc-991d-ef99bb688859" />


And then we started inserting holidays table:

INSERT INTO holidays (holiday_date, holiday_name) VALUES (DATE '2026-12-25', 'Christmas Day');
INSERT INTO holidays (holiday_date, holiday_name) VALUES (DATE '2026-12-26', 'Boxing Day');
INSERT INTO holidays (holiday_date, holiday_name) VALUES (DATE '2027-01-01', 'New Year''s Day');
INSERT INTO holidays (holiday_date, holiday_name) VALUES (DATE '2027-01-02', 'Day after New Year''s Day');
INSERT INTO holidays (holiday_date, holiday_name) VALUES (DATE '2027-02-01', 'National Heroes Day');

This was the output:

<img width="526" height="431" alt="image" src="https://github.com/user-attachments/assets/d03d22a8-51fc-4269-89eb-3286f6ad497b" />


And we checked for holidays in the current year:

SELECT holiday_id, TO_CHAR(holiday_date, 'YYYY-MM-DD DY') AS holiday_day, holiday_name FROM holidays ORDER BY holiday_date;

And the output:

<img width="710" height="336" alt="Holidays in a year" src="https://github.com/user-attachments/assets/cfc7469c-dc30-4f06-bfbe-76508f7df4f1" />

And Then we checked for constraints in holidays and audit_log:

SELECT constraint_name, constraint_type, table_name, status, validated
FROM user_constraints
WHERE table_name IN ('HOLIDAYS','AUDIT_LOG')
ORDER BY table_name, constraint_type, constraint_name;


The output:

<img width="479" height="416" alt="image" src="https://github.com/user-attachments/assets/23767297-7db4-4387-bd80-73bc4e326126" />

To check for audit rows

SELECT COUNT(*) AS audit_rows FROM audit_log;

the Output:

<img width="482" height="346" alt="image" src="https://github.com/user-attachments/assets/cd94f693-95e0-42ad-a2aa-8d8946a86f12" />

## creating  PACKAGE pkg_luxestay_clock

The test clock. It lets the owner simulate a date for the current session, so you can test a Saturday or a holiday on a Tuesday

I used this codes

CREATE OR REPLACE PACKAGE pkg_luxestay_clock AS
  PROCEDURE set_test_date (p_date IN DATE);
  PROCEDURE clear_test_date;
  FUNCTION  current_day     RETURN DATE;        -- the simulated day if set, otherwise today
  FUNCTION  is_test_active  RETURN VARCHAR2;    -- 'Y' or 'N'
END pkg_luxestay_clock;
/
SHOW ERRORS

The output were:

<img width="478" height="425" alt="image" src="https://github.com/user-attachments/assets/2ccae830-142a-4c08-a806-4d31dcbae653" />

## creating PACKAGE BODY pkg_luxestay_clock

I used this codes:

CREATE OR REPLACE PACKAGE BODY pkg_luxestay_clock AS
  g_test_date DATE := NULL;                      -- lives only for the current session

  PROCEDURE set_test_date (p_date IN DATE) IS
  BEGIN
    IF p_date IS NULL THEN
      RAISE_APPLICATION_ERROR(-20006, 'A test date is required');
    END IF;
    g_test_date := TRUNC(p_date);
  EXCEPTION
    WHEN pkg_luxestay_const.e_unexpected THEN
      RAISE;
    WHEN OTHERS THEN
      RAISE_APPLICATION_ERROR(-20006, 'set_test_date failed: ' || SQLERRM);
  END set_test_date;

  PROCEDURE clear_test_date IS
  BEGIN
    g_test_date := NULL;
  END clear_test_date;

  FUNCTION current_day RETURN DATE IS
  BEGIN
    RETURN NVL(g_test_date, TRUNC(SYSDATE));
  END current_day;

  FUNCTION is_test_active RETURN VARCHAR2 IS
  BEGIN
    RETURN CASE WHEN g_test_date IS NULL THEN 'N' ELSE 'Y' END;
  END is_test_active;
END pkg_luxestay_clock;
/
SHOW ERRORS

I got this output:

<img width="484" height="434" alt="image" src="https://github.com/user-attachments/assets/a53e3be8-b833-4072-a6ea-85d4464a484e" />

## creating FUNCTION fn_day_status

The Task 2 function. It returns HOLIDAY, WEEKDAY or ALLOWED

I used this codes

CREATE OR REPLACE FUNCTION fn_day_status (
  p_day IN DATE DEFAULT NULL
) RETURN VARCHAR2 IS
  v_day     DATE;
  v_holiday PLS_INTEGER;
BEGIN
  v_day := TRUNC(NVL(p_day, pkg_luxestay_clock.current_day));

  SELECT COUNT(*) INTO v_holiday FROM holidays WHERE holiday_date = v_day;
  IF v_holiday > 0 THEN
    RETURN 'HOLIDAY';
  END IF;

  IF v_day - TRUNC(v_day, 'IW') <= 4 THEN          -- 0 = Monday ... 4 = Friday
    RETURN 'WEEKDAY';
  END IF;

  RETURN 'ALLOWED';
EXCEPTION
  WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(-20006, 'fn_day_status failed: ' || SQLERRM);
END fn_day_status;
/
SHOW ERRORS

I got This output:

<img width="483" height="431" alt="image" src="https://github.com/user-attachments/assets/892764f6-9c4a-4646-9664-5534171fa7f4" />

## creating VIEW vw_upcoming_holidays

A view of the holidays between today and one month ahead

I used this codes:

CREATE OR REPLACE VIEW vw_upcoming_holidays AS
SELECT holiday_date,
       TRIM(TO_CHAR(holiday_date, 'Day', 'NLS_DATE_LANGUAGE=ENGLISH')) AS day_name,
       holiday_name
  FROM holidays
 WHERE holiday_date BETWEEN TRUNC(SYSDATE) AND ADD_MONTHS(TRUNC(SYSDATE), 1)
WITH READ ONLY CONSTRAINT ro_upcoming_holidays;

SELECT * FROM vw_upcoming_holidays ORDER BY holiday_date;

The output I got:

<img width="478" height="411" alt="image" src="https://github.com/user-attachments/assets/01b79845-6707-4464-b081-498a678fe2da" />

## creating PROCEDURE prc_write_audit

Writes one audit row in its own autonomous transaction

I used this codes:

CREATE OR REPLACE PROCEDURE prc_write_audit (
  p_table_name  IN audit_log.table_name%TYPE,
  p_operation   IN audit_log.operation%TYPE,
  p_result      IN audit_log.result%TYPE,
  p_reason      IN audit_log.reason%TYPE,
  p_checked_day IN audit_log.checked_day%TYPE,
  p_rows        IN audit_log.rows_affected%TYPE DEFAULT NULL
) IS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO audit_log (db_user, table_name, operation, result, reason, checked_day, rows_affected)
  VALUES (SYS_CONTEXT('USERENV', 'SESSION_USER'), p_table_name, p_operation, p_result,
          p_reason, p_checked_day, p_rows);
  COMMIT;                                           -- commits only the audit row
EXCEPTION
  WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(-20006, 'prc_write_audit failed: ' || SQLERRM);
END prc_write_audit;
/
SHOW ERRORS

I got this output:

<img width="476" height="430" alt="image" src="https://github.com/user-attachments/assets/9a7818a7-fd92-4dcb-91f0-5e9c085be2e1" />

## creating PROCEDURE prc_enforce_rule

The rule in one place. Weekday or holiday gives a DENIED row plus error ORA-20010. A weekend gives an ALLOWED row

I used this codes

CREATE OR REPLACE PROCEDURE prc_enforce_rule (
  p_table_name  IN audit_log.table_name%TYPE,
  p_operation   IN audit_log.operation%TYPE,
  p_log_allowed IN VARCHAR2 DEFAULT 'Y'
) IS
  v_day     DATE;
  v_status  VARCHAR2(10);
  v_name    holidays.holiday_name%TYPE;
  v_reason  audit_log.reason%TYPE;
  v_where   VARCHAR2(200);           -- wording used in the message to the user
BEGIN
  v_day    := pkg_luxestay_clock.current_day;
  v_status := fn_day_status(v_day);

  IF v_status = 'ALLOWED' THEN
    IF p_log_allowed = 'Y' THEN
      prc_write_audit(p_table_name, p_operation, 'ALLOWED', 'Weekend and not a public holiday', v_day);
    END IF;
    RETURN;
  END IF;

  IF v_status = 'HOLIDAY' THEN
    SELECT holiday_name INTO v_name FROM holidays WHERE holiday_date = v_day;
    v_reason := 'Public holiday (' || v_name || ')';
    v_where  := 'a public holiday (' || v_name || ')';
  ELSE
    v_reason := 'Weekday (Monday to Friday)';
    v_where  := 'a weekday (Monday to Friday)';
  END IF;

  prc_write_audit(p_table_name, p_operation, 'DENIED', v_reason, v_day);     -- saved even though the change is cancelled

  RAISE_APPLICATION_ERROR(-20010, 'DENIED: ' || p_operation || ' on ' || p_table_name
    || ' is not allowed on ' || v_where
    || '. Date checked: ' || TRIM(TO_CHAR(v_day, 'Day', 'NLS_DATE_LANGUAGE=ENGLISH'))
    || ' ' || TO_CHAR(v_day, 'YYYY-MM-DD'));
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE IN (-20010, -20006) THEN
      RAISE;                                         -- keep our own clear message
    END IF;
    RAISE_APPLICATION_ERROR(-20006, 'prc_enforce_rule failed: ' || SQLERRM);
END prc_enforce_rule;
/
SHOW ERRORS

I got this output:

<img width="483" height="445" alt="image" src="https://github.com/user-attachments/assets/c3a8645c-e5ad-46b1-a3a3-e74ac11bd69b" />

## Testing the procedures and function

I sued this codes:

SET SERVEROUTPUT ON SIZE UNLIMITED
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb_name, TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;
I got this as an output:

<img width="499" height="341" alt="image" src="https://github.com/user-attachments/assets/d6ea781c-a652-42f4-ab8b-91dff645757d" />



We continue with the codes:

DECLARE
  v_pass   PLS_INTEGER := 0;
  v_fail   PLS_INTEGER := 0;
  v_actual VARCHAR2(200);
  v_before PLS_INTEGER;
  v_after  PLS_INTEGER;

  PROCEDURE report (p_id IN VARCHAR2, p_what IN VARCHAR2, p_expected IN VARCHAR2, p_actual IN VARCHAR2) IS
  BEGIN
    IF NVL(p_expected, '~') = NVL(p_actual, '~') THEN
      v_pass := v_pass + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' PASS');
    ELSE
      v_fail := v_fail + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' FAIL');
    END IF;
  END report;
BEGIN
  pkg_luxestay_clock.clear_test_date;

  BEGIN
    v_actual := fn_day_status(DATE '2026-12-15');
    report('R01','Tuesday 2026-12-15: normal weekday','WEEKDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R01','Tuesday 2026-12-15: normal weekday','WEEKDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-14');
    report('R02','Monday 2026-12-14: edge, first weekday','WEEKDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R02','Monday 2026-12-14: edge, first weekday','WEEKDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-18');
    report('R03','Friday 2026-12-18: edge, last weekday','WEEKDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R03','Friday 2026-12-18: edge, last weekday','WEEKDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-19');
    report('R04','Saturday 2026-12-19: weekend, not a holiday','ALLOWED', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R04','Saturday 2026-12-19: weekend, not a holiday','ALLOWED','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-20');
    report('R05','Sunday 2026-12-20: weekend, not a holiday','ALLOWED', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R05','Sunday 2026-12-20: weekend, not a holiday','ALLOWED','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-25');
    report('R06','Friday 2026-12-25: holiday and weekday','HOLIDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R06','Friday 2026-12-25: holiday and weekday','HOLIDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2026-12-26');
    report('R07','Saturday 2026-12-26: holiday on a weekend','HOLIDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R07','Saturday 2026-12-26: holiday on a weekend','HOLIDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2027-01-01');
    report('R08','Friday 2027-01-01: holiday after the year end','HOLIDAY', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R08','Friday 2027-01-01: holiday after the year end','HOLIDAY','ORA-' || ABS(SQLCODE));
  END;
  BEGIN
    v_actual := fn_day_status(DATE '2027-01-09');
    report('R09','Saturday 2027-01-09: weekend in the new year','ALLOWED', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R09','Saturday 2027-01-09: weekend in the new year','ALLOWED','ORA-' || ABS(SQLCODE));
  END;

  -- Test clock: simulate a Saturday, then a Tuesday, without changing the computer date
  BEGIN
    pkg_luxestay_clock.set_test_date(DATE '2026-12-19');
    v_actual := fn_day_status(NULL);
    report('R10','Test clock set to Saturday 2026-12-19, function called with NULL','ALLOWED', v_actual);
  EXCEPTION WHEN OTHERS THEN
    report('R10','Test clock set to Saturday 2026-12-19, function called with NULL','ALLOWED','ORA-' || ABS(SQLCODE));
  END;

  BEGIN
    pkg_luxestay_clock.set_test_date(NULL);
    report('R11','set_test_date(NULL): invalid, date required','ORA-20006','no error');
  EXCEPTION WHEN OTHERS THEN
    report('R11','set_test_date(NULL): invalid, date required','ORA-20006','ORA-' || ABS(SQLCODE));
  END;

  
  pkg_luxestay_clock.set_test_date(DATE '2026-12-15');         
  SELECT COUNT(*) INTO v_before FROM audit_log WHERE result = 'DENIED';
  BEGIN
    prc_enforce_rule('BOOKING', 'INSERT');
    report('R12','Tuesday: prc_enforce_rule must raise an error','ORA-20010','no error');
  EXCEPTION WHEN OTHERS THEN
    report('R12','Tuesday: prc_enforce_rule must raise an error','ORA-20010','ORA-' || ABS(SQLCODE));
    DBMS_OUTPUT.PUT_LINE('     message shown to the user: ' || SQLERRM);
  END;
  ROLLBACK;                                                      
  SELECT COUNT(*) INTO v_after FROM audit_log WHERE result = 'DENIED';
  report('R13','DENIED audit row is still saved after ROLLBACK (new rows)','1', TO_CHAR(v_after - v_before));

 
  pkg_luxestay_clock.set_test_date(DATE '2026-12-19');
  SELECT COUNT(*) INTO v_before FROM audit_log WHERE result = 'ALLOWED';
  BEGIN
    prc_enforce_rule('BOOKING', 'INSERT');
    report('R14','Saturday: prc_enforce_rule allows and logs ALLOWED','no error','no error');
  EXCEPTION WHEN OTHERS THEN
    report('R14','Saturday: prc_enforce_rule allows and logs ALLOWED','no error','ORA-' || ABS(SQLCODE));
  END;
  SELECT COUNT(*) INTO v_after FROM audit_log WHERE result = 'ALLOWED';
  report('R15','ALLOWED audit row written (new rows)','1', TO_CHAR(v_after - v_before));

  
  pkg_luxestay_clock.set_test_date(DATE '2026-12-25');
  BEGIN
    prc_enforce_rule('BOOKING', 'DELETE');
    report('R16','Holiday 2026-12-25: prc_enforce_rule must raise an error','ORA-20010','no error');
  EXCEPTION WHEN OTHERS THEN
    report('R16','Holiday 2026-12-25: prc_enforce_rule must raise an error','ORA-20010','ORA-' || ABS(SQLCODE));
    DBMS_OUTPUT.PUT_LINE('     message shown to the user: ' || SQLERRM);
  END;
  ROLLBACK;

  pkg_luxestay_clock.clear_test_date;
  DBMS_OUTPUT.PUT_LINE('---------------------------------------------');
  DBMS_OUTPUT.PUT_LINE('Tests passed: ' || v_pass || '   failed: ' || v_fail);
END;
/


The output were

<img width="649" height="449" alt="image" src="https://github.com/user-attachments/assets/d859a6fd-65a2-42ae-bc20-da86901a318c" />
<img width="647" height="445" alt="image" src="https://github.com/user-attachments/assets/9c23e8a2-da5c-47eb-afde-48e4e1dc91c1" />

 
 
 showing the DB User and operation and reason

 
SET LINESIZE 220
COLUMN db_user FORMAT A14
COLUMN reason FORMAT A40
SELECT audit_id, db_user, TO_CHAR(action_time,'YYYY-MM-DD HH24:MI:SS') AS action_time, table_name, operation, result, reason, checked_day
FROM audit_log ORDER BY audit_id;

I got this output

<img width="677" height="341" alt="image" src="https://github.com/user-attachments/assets/41aa80b5-5478-4507-9e45-cd2855bfdb83" />


## creating TRIGGER trg_booking_occupancy_bi

I used this codes:

CREATE OR REPLACE TRIGGER trg_booking_occupancy_bi
BEFORE INSERT ON booking_occupancy
BEGIN
  prc_enforce_rule('BOOKING_OCCUPANCY', 'INSERT');
END trg_booking_occupancy_bi;
/
SHOW ERRORS

The output where:

<img width="548" height="407" alt="image" src="https://github.com/user-attachments/assets/ee6f061e-0dcc-4f25-b534-08c572192310" />


## creating TRIGGER trg_booking_occupancy_bu

I used this codes:

CREATE OR REPLACE TRIGGER trg_booking_occupancy_bu
BEFORE UPDATE ON booking_occupancy
BEGIN
  prc_enforce_rule('BOOKING_OCCUPANCY', 'UPDATE');
END trg_booking_occupancy_bu;
/
SHOW ERRORS

The Output is:

<img width="548" height="418" alt="image" src="https://github.com/user-attachments/assets/fb7258f2-490f-440f-a09b-88e1617ea62f" />


## creating TRIGGER trg_booking_occupancy_bd

I used this codes:

CREATE OR REPLACE TRIGGER trg_booking_occupancy_bd
BEFORE DELETE ON booking_occupancy
BEGIN
  prc_enforce_rule('BOOKING_OCCUPANCY', 'DELETE');
END trg_booking_occupancy_bd;
/
SHOW ERRORS

I got this output:

<img width="550" height="418" alt="image" src="https://github.com/user-attachments/assets/e8605771-8b94-4289-af94-71abd9bf7296" />

## creating TRIGGER trg_booking_compound

CREATE OR REPLACE TRIGGER trg_booking_compound
FOR INSERT OR UPDATE OR DELETE ON booking
COMPOUND TRIGGER

  v_operation audit_log.operation%TYPE;
  v_rows      PLS_INTEGER := 0;

  BEFORE STATEMENT IS
  BEGIN
    v_operation := CASE WHEN INSERTING THEN 'INSERT' WHEN UPDATING THEN 'UPDATE' ELSE 'DELETE' END;
    v_rows := 0;
    prc_enforce_rule('BOOKING', v_operation, 'N');     -- 'N': the ALLOWED row is written below, with the row count
  END BEFORE STATEMENT;

  AFTER EACH ROW IS
  BEGIN
    v_rows := v_rows + 1;
  END AFTER EACH ROW;

  AFTER STATEMENT IS
  BEGIN
    prc_write_audit('BOOKING', v_operation, 'ALLOWED', 'Weekend and not a public holiday',
                    pkg_luxestay_clock.current_day, v_rows);
  END AFTER STATEMENT;

END trg_booking_compound;
/
SHOW ERRORS

I got this output:

<img width="547" height="415" alt="TRIGGER trg_booking_compound no error compiled" src="https://github.com/user-attachments/assets/9a454836-5fd1-486e-b734-bfc524e43b42" />



We disabled the trigger so that which switches the rule off by using this codes


ALTER TRIGGER trg_booking_occupancy_bi DISABLE;
ALTER TRIGGER trg_booking_occupancy_bu DISABLE;
ALTER TRIGGER trg_booking_occupancy_bd DISABLE;
ALTER TRIGGER trg_booking_compound DISABLE;

The output were:

<img width="549" height="412" alt="image" src="https://github.com/user-attachments/assets/8a235fca-15cb-44b4-8aff-7a5dd87d77be" />
<img width="550" height="450" alt="image" src="https://github.com/user-attachments/assets/3214708f-e162-43df-bde1-558fc436c369" />



## Enable triggers
And later I switches the rule on and 

I used this codes:

ALTER TRIGGER trg_booking_occupancy_bi ENABLE;
ALTER TRIGGER trg_booking_occupancy_bu ENABLE;
ALTER TRIGGER trg_booking_occupancy_bd ENABLE;
ALTER TRIGGER trg_booking_compound     ENABLE;

SELECT trigger_name, table_name, trigger_type, triggering_event, status
FROM user_triggers
WHERE trigger_name LIKE 'TRG\_BOOKING%' ESCAPE '\'
ORDER BY table_name, trigger_name;

The output is

<img width="560" height="428" alt="Proof Enabled trigger" src="https://github.com/user-attachments/assets/595cac13-d996-47d2-be3e-2153eed5cccd" />


SET SERVEROUTPUT ON SIZE UNLIMITED
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb_name, SYS_CONTEXT('USERENV','SESSION_USER') AS db_user,
       TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;

DECLARE
  v_pass PLS_INTEGER := 0;
  v_fail PLS_INTEGER := 0;
  v_last_msg VARCHAR2(500);
  v_start_id PLS_INTEGER;
  v_s_book PLS_INTEGER;  v_s_occ PLS_INTEGER;  v_x PLS_INTEGER;
  v_text VARCHAR2(50);

  c_ins_occ CONSTANT VARCHAR2(400) := 'INSERT INTO booking_occupancy (booking_id, guest_category_id, guest_count) VALUES (999999, 1, 1)';
  c_ins_occ_ok CONSTANT VARCHAR2(400) := 'INSERT INTO booking_occupancy (booking_id, guest_category_id, guest_count) SELECT (SELECT MAX(booking_id) FROM booking), (SELECT MIN(guest_category_id) FROM guest_category), 1 FROM dual';
  c_upd_occ CONSTANT VARCHAR2(400) := 'UPDATE booking_occupancy SET guest_count = guest_count WHERE booking_id = (SELECT MIN(booking_id) FROM booking_occupancy)';
  c_del_occ CONSTANT VARCHAR2(400) := 'DELETE FROM booking_occupancy WHERE booking_id = -1';
  c_ins_bk  CONSTANT VARCHAR2(800) := 'INSERT INTO booking (booking_id, hotel_id, arrival_date_id, meal_plan_id, market_segment_id, channel_id, customer_type_id, deposit_type_id, status_id, reserved_room_type_code, assigned_room_type_code, status_date) SELECT seq_booking_id.NEXTVAL, hotel_id, arrival_date_id, meal_plan_id, market_segment_id, channel_id, customer_type_id, deposit_type_id, status_id, reserved_room_type_code, assigned_room_type_code, status_date FROM booking WHERE booking_id = (SELECT MIN(booking_id) FROM booking)';
  c_upd_bk  CONSTANT VARCHAR2(400) := 'UPDATE booking SET adr = adr WHERE booking_id = (SELECT MIN(booking_id) FROM booking)';
  c_del_bk  CONSTANT VARCHAR2(400) := 'DELETE FROM booking WHERE booking_id = -1';

  PROCEDURE report (p_id IN VARCHAR2, p_what IN VARCHAR2, p_expected IN VARCHAR2, p_actual IN VARCHAR2) IS
  BEGIN
    IF NVL(p_expected, '~') = NVL(p_actual, '~') THEN
      v_pass := v_pass + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,62) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' PASS');
    ELSE
      v_fail := v_fail + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,62) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' FAIL');
    END IF;
    IF p_actual LIKE 'ORA-%' AND v_last_msg IS NOT NULL THEN
      DBMS_OUTPUT.PUT_LINE('       message shown to the user: ' || v_last_msg);
    END IF;
  END report;

  -- runs one statement as if today were p_day; returns OK or the Oracle error code
  
  FUNCTION run (p_day IN DATE, p_sql IN VARCHAR2) RETURN VARCHAR2 IS
  BEGIN
    pkg_luxestay_clock.set_test_date(p_day);
    v_last_msg := NULL;
    EXECUTE IMMEDIATE p_sql;
    RETURN 'OK';
  EXCEPTION WHEN OTHERS THEN
    v_last_msg := SQLERRM;
    RETURN 'ORA-' || ABS(SQLCODE);
  END run;
BEGIN
  SELECT NVL(MAX(audit_id), 0) INTO v_start_id FROM audit_log;
  SELECT COUNT(*) INTO v_s_book FROM booking;
  SELECT COUNT(*) INTO v_s_occ  FROM booking_occupancy;

  DBMS_OUTPUT.PUT_LINE('=== Weekday (Tuesday 2026-12-15): every change must be denied ===');
  report('T01','INSERT on BOOKING_OCCUPANCY on a weekday (simple trigger)','ORA-20010', run(DATE '2026-12-15', c_ins_occ));
  report('T02','UPDATE on BOOKING_OCCUPANCY on a weekday (simple trigger)','ORA-20010', run(DATE '2026-12-15', c_upd_occ));
  report('T03','DELETE on BOOKING_OCCUPANCY on a weekday (simple trigger)','ORA-20010', run(DATE '2026-12-15', c_del_occ));
  report('T04','INSERT on BOOKING on a weekday (compound trigger)','ORA-20010', run(DATE '2026-12-15', c_ins_bk));
  report('T05','UPDATE on BOOKING on a weekday (compound trigger)','ORA-20010', run(DATE '2026-12-15', c_upd_bk));
  report('T06','DELETE on BOOKING on a weekday (compound trigger)','ORA-20010', run(DATE '2026-12-15', c_del_bk));

  DBMS_OUTPUT.PUT_LINE('=== Public holidays: denied, even on a weekend ===');
  report('T07','INSERT on BOOKING on Saturday 2026-12-26 (Boxing Day)','ORA-20010', run(DATE '2026-12-26', c_ins_bk));
  report('T08','UPDATE on BOOKING_OCCUPANCY on Friday 2026-12-25 (Christmas Day)','ORA-20010', run(DATE '2026-12-25', c_upd_occ));
  report('T09','DELETE on BOOKING on Friday 2027-01-01 (New Year)','ORA-20010', run(DATE '2027-01-01', c_del_bk));

  DBMS_OUTPUT.PUT_LINE('=== Weekend (Saturday 2026-12-19), not a holiday: allowed ===');
  report('T10','INSERT on BOOKING on a weekend','OK', run(DATE '2026-12-19', c_ins_bk));
  report('T11','UPDATE on BOOKING on a weekend','OK', run(DATE '2026-12-19', c_upd_bk));
  report('T12','DELETE on BOOKING on a weekend (no rows match)','OK', run(DATE '2026-12-19', c_del_bk));
  report('T13','INSERT on BOOKING_OCCUPANCY on a weekend','OK', run(DATE '2026-12-19', c_ins_occ_ok));
  report('T14','UPDATE on BOOKING_OCCUPANCY on a weekend','OK', run(DATE '2026-12-19', c_upd_occ));
  report('T15','DELETE on BOOKING_OCCUPANCY on a weekend (no rows match)','OK', run(DATE '2026-12-19', c_del_occ));

  DBMS_OUTPUT.PUT_LINE('=== Audit log: every attempt is recorded ===');
  SELECT COUNT(*) INTO v_x FROM audit_log WHERE audit_id > v_start_id AND result = 'DENIED';
  report('T16','DENIED rows written by this test (6 weekday + 3 holiday)','9', TO_CHAR(v_x));
  SELECT COUNT(*) INTO v_x FROM audit_log WHERE audit_id > v_start_id AND result = 'ALLOWED';
  report('T17','ALLOWED rows written by this test (6 weekend statements)','6', TO_CHAR(v_x));
  SELECT COUNT(*) INTO v_x FROM audit_log WHERE audit_id > v_start_id AND db_user = SYS_CONTEXT('USERENV','SESSION_USER');
  report('T18','Every new audit row carries the user name (all 15 rows)','15', TO_CHAR(v_x));
  SELECT rows_affected INTO v_x FROM audit_log
   WHERE audit_id > v_start_id AND table_name = 'BOOKING' AND operation = 'INSERT' AND result = 'ALLOWED';
  report('T19','Compound trigger logged the row count of the INSERT (1 row)','1', TO_CHAR(v_x));
  SELECT rows_affected INTO v_x FROM audit_log
   WHERE audit_id > v_start_id AND table_name = 'BOOKING' AND operation = 'DELETE' AND result = 'ALLOWED';
  report('T20','Compound trigger logged the row count of the DELETE (0 rows)','0', TO_CHAR(v_x));

  ROLLBACK;                                              -- undo the allowed weekend changes; audit rows stay
  pkg_luxestay_clock.clear_test_date;
  DBMS_OUTPUT.PUT_LINE('=== After ROLLBACK ===');
  SELECT COUNT(*) INTO v_x FROM booking;
  report('T21','Booking count as at the start (the weekend insert was undone)', TO_CHAR(v_s_book), TO_CHAR(v_x));
  SELECT COUNT(*) INTO v_x FROM booking_occupancy;
  report('T22','Occupancy count as at the start', TO_CHAR(v_s_occ), TO_CHAR(v_x));

  DBMS_OUTPUT.PUT_LINE('---------------------------------------------');
  DBMS_OUTPUT.PUT_LINE('Tests passed: ' || v_pass || '   failed: ' || v_fail);
EXCEPTION
  WHEN OTHERS THEN
    pkg_luxestay_clock.clear_test_date;
    DBMS_OUTPUT.PUT_LINE('Test script stopped: ' || SQLERRM);
    RAISE;
END;
/


The output were :

<img width="960" height="488" alt="image" src="https://github.com/user-attachments/assets/1364b152-7341-4281-a66b-7f2e886cd62e" />
<img width="960" height="493" alt="image" src="https://github.com/user-attachments/assets/b3d6a6a0-ef41-4740-b770-9c6c8ecfbe95" />


Let's continue with the codes :


SET LINESIZE 230
COLUMN db_user FORMAT A14
COLUMN reason FORMAT A38
SELECT audit_id, db_user, TO_CHAR(action_time,'YYYY-MM-DD HH24:MI:SS') AS action_time,
       table_name, operation, result, reason, TO_CHAR(checked_day,'YYYY-MM-DD DY') AS checked_day, rows_affected
FROM audit_log
WHERE action_time >= SYSTIMESTAMP - INTERVAL '10' MINUTE
ORDER BY audit_id;

The output where:

<img width="809" height="454" alt="image" src="https://github.com/user-attachments/assets/8754f1e0-85dc-4ae2-926d-6403736c3516" />

## Creating Security roles users


I used this codes:


CREATE ROLE r_luxe_employee;
CREATE ROLE r_luxe_viewer;

This is the output:





 Employee role: read data + execute the business procedures and functions

GRANT SELECT ON hotel TO r_luxe_employee;
GRANT SELECT ON calendar_date TO r_luxe_employee;
GRANT SELECT ON meal_plan TO r_luxe_employee;
GRANT SELECT ON market_segment TO r_luxe_employee;
GRANT SELECT ON distribution_channel TO r_luxe_employee;
GRANT SELECT ON customer_type TO r_luxe_employee;
GRANT SELECT ON deposit_type TO r_luxe_employee;
GRANT SELECT ON reservation_status TO r_luxe_employee;
GRANT SELECT ON room_type TO r_luxe_employee;
GRANT SELECT ON country TO r_luxe_employee;
GRANT SELECT ON agent TO r_luxe_employee;
GRANT SELECT ON company TO r_luxe_employee;
GRANT SELECT ON guest_category TO r_luxe_employee;
GRANT SELECT ON booking TO r_luxe_employee;
GRANT SELECT ON booking_occupancy TO r_luxe_employee;
GRANT SELECT ON holidays TO r_luxe_employee;
GRANT SELECT ON vw_booking_details TO r_luxe_employee;
GRANT SELECT ON vw_monthly_revenue TO r_luxe_employee;
GRANT SELECT ON vw_booking_overview_ro TO r_luxe_employee;
GRANT SELECT ON vw_upcoming_holidays TO r_luxe_employee;
GRANT EXECUTE ON pkg_luxestay_booking TO r_luxe_employee;
GRANT EXECUTE ON prc_adjust_adr TO r_luxe_employee;
GRANT EXECUTE ON prc_flag_no_shows TO r_luxe_employee;
GRANT EXECUTE ON fn_total_nights TO r_luxe_employee;
GRANT EXECUTE ON fn_booking_cost TO r_luxe_employee;
GRANT EXECUTE ON fn_is_valid_stay TO r_luxe_employee;
GRANT EXECUTE ON fn_get_hotel_id TO r_luxe_employee;
GRANT EXECUTE ON fn_loyalty_tier TO r_luxe_employee;
GRANT EXECUTE ON fn_day_status TO r_luxe_employee;

 Viewer role: only the protected read-only views (no prices, no base tables)

GRANT SELECT ON vw_booking_overview_ro TO r_luxe_viewer;
GRANT SELECT ON vw_upcoming_holidays   TO r_luxe_viewer;

-- NOT granted to anybody except the owner: AUDIT_LOG (nobody can read or forge it), pkg_luxestay_clock (the test clock),
-- prc_write_audit and prc_enforce_rule (called by the triggers, which run with the owner's rights).

Users created and connection connected successful
I used this codes:

CREATE USER luxe_employee IDENTIFIED BY "&emp_pwd" DEFAULT TABLESPACE luxe_data TEMPORARY TABLESPACE luxe_temp;
CREATE USER luxe_viewer   IDENTIFIED BY "&view_pwd" DEFAULT TABLESPACE luxe_data TEMPORARY TABLESPACE luxe_temp;
CREATE USER luxe_nobody   IDENTIFIED BY "&nobody_pwd" DEFAULT TABLESPACE luxe_data TEMPORARY TABLESPACE luxe_temp;

the output:
<img width="581" height="377" alt="LUXE_NOBODY_CONNECTION created successful" src="https://github.com/user-attachments/assets/b6b848da-f58d-4ca3-ad2e-cd8d96f702d3" />

<img width="575" height="371" alt="LUXE_EMPLOYEE_CONNECTION created successful" src="https://github.com/user-attachments/assets/389392de-a4e1-472b-9c56-9908510e9336" />

<img width="580" height="376" alt="LUXE_VIEWER_CONNECTION created successful" src="https://github.com/user-attachments/assets/63a3e358-a324-46e7-930d-e54c355a46eb" />


Continue with the code:

GRANT CREATE SESSION TO luxe_employee;
GRANT CREATE SESSION TO luxe_viewer;
GRANT CREATE SESSION TO luxe_nobody;             
GRANT r_luxe_employee TO luxe_employee;
GRANT r_luxe_viewer   TO luxe_viewer;


The ones who has role and what each role may do


SELECT grantee, granted_role FROM dba_role_privs WHERE grantee LIKE 'LUXE\_%' ESCAPE '\' ORDER BY grantee;
SELECT grantee, table_name, privilege FROM dba_tab_privs
WHERE grantee IN ('R_LUXE_EMPLOYEE','R_LUXE_VIEWER') AND owner = 'ARLENE_ADMIN'
ORDER BY grantee, privilege, table_name;


The output Where:

<img width="485" height="445" alt="Privilege executed 2" src="https://github.com/user-attachments/assets/eb5edcae-b798-4340-8fcb-e9ee45746d4e" />
<img width="485" height="431" alt="Privilege executed" src="https://github.com/user-attachments/assets/f949e458-fa53-4423-9a1b-fe35e4a5df4f" />



To see all  the necessary conclusion

SELECT username, account_status FROM dba_users WHERE username LIKE 'LUXE\_%' ESCAPE '\';
SELECT role FROM dba_roles WHERE role LIKE 'R\_LUXE%' ESCAPE '\';
SELECT grantee, granted_role FROM dba_role_privs WHERE grantee LIKE 'LUXE\_%' ESCAPE '\';
SELECT grantee, privilege FROM dba_sys_privs WHERE grantee LIKE 'LUXE\_%' ESCAPE '\';
SELECT grantee, COUNT(*) AS object_grants FROM dba_tab_privs
WHERE grantee IN ('R_LUXE_EMPLOYEE','R_LUXE_VIEWER') AND owner = 'ARLENE_ADMIN' GROUP BY grantee;

The output where:

Roles used:
<img width="575" height="410" alt="image" src="https://github.com/user-attachments/assets/ac1a4ace-a2bc-425d-a637-dc52e5ea7b09" />


Grantee and Granted roles:
<img width="574" height="416" alt="image" src="https://github.com/user-attachments/assets/c242f320-9d4f-47c1-afc4-95eca7f7aca7" />



Grantee and privilege:
<img width="572" height="416" alt="image" src="https://github.com/user-attachments/assets/fa518601-19a9-43cf-b217-d2abdafb8d66" />



Grantee and object grants:
<img width="574" height="416" alt="Grantee and granted roles" src="https://github.com/user-attachments/assets/808e7c81-f6d7-4271-be1f-eda4faf6b2d7" />

## Testing access or security controls on all connection

I used this code on all connections:

SET SERVEROUTPUT ON SIZE UNLIMITED
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb_name, SYS_CONTEXT('USERENV','SESSION_USER') AS db_user,
       TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;

DECLARE
  v_user VARCHAR2(30) := SYS_CONTEXT('USERENV','SESSION_USER');
  v_pass PLS_INTEGER := 0;
  v_fail PLS_INTEGER := 0;
  v_last_msg VARCHAR2(500);
  v_n NUMBER;
  v_status VARCHAR2(20);
  v_trg VARCHAR2(20);

  PROCEDURE report (p_id IN VARCHAR2, p_what IN VARCHAR2, p_expected IN VARCHAR2, p_actual IN VARCHAR2) IS
  BEGIN
    IF NVL(p_expected, '~') = NVL(p_actual, '~') THEN
      v_pass := v_pass + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' PASS');
    ELSE
      v_fail := v_fail + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,58) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' FAIL');
    END IF;
    IF p_actual LIKE 'ORA-%' AND v_last_msg IS NOT NULL THEN
      DBMS_OUTPUT.PUT_LINE('       message shown to the user: ' || SUBSTR(v_last_msg, 1, 200));
    END IF;
  END report;

  FUNCTION q (p_sql IN VARCHAR2) RETURN VARCHAR2 IS      -- a query
  BEGIN
    v_last_msg := NULL;
    EXECUTE IMMEDIATE p_sql INTO v_n;
    RETURN 'OK';
  EXCEPTION WHEN OTHERS THEN
    v_last_msg := SQLERRM;  RETURN 'ORA-' || ABS(SQLCODE);
  END q;

  FUNCTION x (p_sql IN VARCHAR2) RETURN VARCHAR2 IS      -- a statement or block
  BEGIN
    v_last_msg := NULL;
    EXECUTE IMMEDIATE p_sql;
    RETURN 'OK';
  EXCEPTION WHEN OTHERS THEN
    v_last_msg := SQLERRM;  RETURN 'ORA-' || ABS(SQLCODE);
  END x;

  FUNCTION expect (p_emp IN VARCHAR2, p_view IN VARCHAR2, p_none IN VARCHAR2) RETURN VARCHAR2 IS
  BEGIN
    RETURN CASE v_user WHEN 'LUXE_EMPLOYEE' THEN p_emp WHEN 'LUXE_VIEWER' THEN p_view WHEN 'LUXE_NOBODY' THEN p_none
                       ELSE 'run as one of the 3 users' END;
  END expect;
BEGIN
  DBMS_OUTPUT.PUT_LINE('User tested: ' || v_user);
  IF v_user NOT IN ('LUXE_EMPLOYEE', 'LUXE_VIEWER', 'LUXE_NOBODY') THEN
    DBMS_OUTPUT.PUT_LINE('STOPPED: run this test in the LUXE_EMPLOYEE, LUXE_VIEWER and LUXE_NOBODY connections, not as the owner.');
    RETURN;
  END IF;

  DBMS_OUTPUT.PUT_LINE('=== Reading ===');
  report('A01','SELECT on BOOKING (base table)', expect('OK','ORA-942','ORA-942'), q('SELECT COUNT(*) FROM arlene_admin.booking'));
  report('A02','SELECT on the read-only view VW_BOOKING_OVERVIEW_RO', expect('OK','OK','ORA-942'), q('SELECT COUNT(*) FROM arlene_admin.vw_booking_overview_ro'));
  report('A03','SELECT on a lookup table (HOTEL)', expect('OK','ORA-942','ORA-942'), q('SELECT COUNT(*) FROM arlene_admin.hotel'));
  report('A04','SELECT on AUDIT_LOG (only the owner may read it)', expect('ORA-942','ORA-942','ORA-942'), q('SELECT COUNT(*) FROM arlene_admin.audit_log'));

  DBMS_OUTPUT.PUT_LINE('=== Changing data directly (must be blocked for everybody) ===');
  report('A05','INSERT into BOOKING_OCCUPANCY', expect('ORA-1031','ORA-942','ORA-942'),
         x('INSERT INTO arlene_admin.booking_occupancy (booking_id, guest_category_id, guest_count) VALUES (999999, 1, 1)'));
  report('A06','UPDATE on BOOKING', expect('ORA-1031','ORA-942','ORA-942'),
         x('UPDATE arlene_admin.booking SET adr = adr WHERE booking_id = -1'));
  report('A07','DELETE on BOOKING', expect('ORA-1031','ORA-942','ORA-942'),
         x('DELETE FROM arlene_admin.booking WHERE booking_id = -1'));
  report('A08','INSERT into AUDIT_LOG (forging a log row)', expect('ORA-942','ORA-942','ORA-942'),
         x('INSERT INTO arlene_admin.audit_log (db_user, table_name, operation, result, checked_day) VALUES (''X'', ''BOOKING'', ''INSERT'', ''ALLOWED'', SYSDATE)'));

  DBMS_OUTPUT.PUT_LINE('=== PL/SQL objects ===');
  report('A09','Call a function (fn_total_nights)', expect('OK','ORA-6550','ORA-6550'),
         x('DECLARE v NUMBER; BEGIN v := arlene_admin.fn_total_nights(1, 2); END;'));
  report('A10','Call cancel_booking for a booking that does not exist', expect('ORA-20002','ORA-6550','ORA-6550'),
         x('DECLARE m VARCHAR2(200); BEGIN arlene_admin.pkg_luxestay_booking.cancel_booking(99999999, m); END;'));
  report('A11','Use the test clock (owner only)', expect('ORA-6550','ORA-6550','ORA-6550'),
         x('BEGIN arlene_admin.pkg_luxestay_clock.set_test_date(SYSDATE); END;'));
  report('A12','Forge an audit row with prc_write_audit', expect('ORA-6550','ORA-6550','ORA-6550'),
         x('BEGIN arlene_admin.prc_write_audit(''BOOKING'', ''INSERT'', ''ALLOWED'', ''forged'', SYSDATE); END;'));

  -- The employee can only change data through the procedures, and the weekday rule still applies.
  -- Run only when it is a weekday or holiday AND the trigger is enabled, so no real booking can be created.
  IF v_user = 'LUXE_EMPLOYEE' THEN
    DBMS_OUTPUT.PUT_LINE('=== Employee uses the procedure on a forbidden day ===');
    v_status := arlene_admin.fn_day_status;
    SELECT MAX(status) INTO v_trg FROM all_triggers WHERE owner = 'ARLENE_ADMIN' AND trigger_name = 'TRG_BOOKING_COMPOUND';
    IF v_status IN ('WEEKDAY','HOLIDAY') AND v_trg = 'ENABLED' THEN
      report('A13','create_booking by the employee on a ' || LOWER(v_status) || ': the rule still denies it', 'ORA-20006',
             x('DECLARE v_id NUMBER; BEGIN arlene_admin.pkg_luxestay_booking.create_booking(''City Hotel'', SYSDATE + 30, 1, 1, 1, 0, 0, 50, ''A'', ''Direct'', ''Direct'', ''Transient'', ''No Deposit'', ''BB'', v_id); END;'));
    ELSE
      DBMS_OUTPUT.PUT_LINE('A13 skipped: today is not a forbidden day (or the trigger is off), so the call would create a real booking.');
    END IF;
  END IF;

  DBMS_OUTPUT.PUT_LINE('---------------------------------------------');
  DBMS_OUTPUT.PUT_LINE('Tests passed: ' || v_pass || '   failed: ' || v_fail);
END;
/

The output where:

On LUXE_EMPLOYEE_CONNECTION

<img width="762" height="290" alt="image" src="https://github.com/user-attachments/assets/89e236ba-ba95-4ab9-89f2-fcdc9290f661" />

<img width="766" height="513" alt="image" src="https://github.com/user-attachments/assets/a7366a8c-50a3-450e-a6e0-f3643c426824" />
<img width="761" height="494" alt="image" src="https://github.com/user-attachments/assets/4641e68d-8a12-4ab8-8ef4-ac13a7885b55" />




ON LUXE_VIEWER_CONNECTION

<img width="766" height="332" alt="image" src="https://github.com/user-attachments/assets/2d21afc9-d4e0-460b-b6a5-7ed61afa0971" />

<img width="758" height="493" alt="image" src="https://github.com/user-attachments/assets/6154e8ce-2dc3-45a0-867e-0706d4979718" />
<img width="763" height="510" alt="image" src="https://github.com/user-attachments/assets/4cb94f6e-d029-454a-bc03-91e75c71fdc6" />




ON LUXE_NOBODY_CONNECTION

<img width="761" height="406" alt="image" src="https://github.com/user-attachments/assets/7fd3aa94-bb59-4f13-b9d7-c738071b017c" />

<img width="764" height="495" alt="image" src="https://github.com/user-attachments/assets/bdea1304-c2bc-4456-8edb-b38c90ae9115" />
<img width="761" height="503" alt="image" src="https://github.com/user-attachments/assets/37d32ef3-81f4-4db8-a4a7-7132722450c0" />

## SQL Injection Demo

I used this codes:

creating PROCEDURE prc_demo_search_unsafe


CREATE OR REPLACE PROCEDURE prc_demo_search_unsafe (
  p_country IN  VARCHAR2,
  p_count   OUT NUMBER
) IS
  v_sql VARCHAR2(500);
BEGIN
  v_sql := 'SELECT COUNT(*) FROM booking WHERE country_code = ''' || p_country || '''';   -- DANGER: input becomes SQL
  EXECUTE IMMEDIATE v_sql INTO p_count;
END prc_demo_search_unsafe;
/
SHOW ERRORS


The Output where:

<img width="505" height="428" alt="image" src="https://github.com/user-attachments/assets/cf4ff6cb-c221-4758-a5aa-c2e3d3156954" />


Continue with creating PROCEDURE prc_search_bookings_by_country


CREATE OR REPLACE PROCEDURE prc_search_bookings_by_country (
  p_country IN  booking.country_code%TYPE,
  p_count   OUT NUMBER
) IS
BEGIN
  p_count := NULL;

  -- Layer 1: allow-list validation (2 to 5 letters only)
  IF p_country IS NULL OR NOT REGEXP_LIKE(p_country, '^[A-Za-z]{2,5}$') THEN
    RAISE_APPLICATION_ERROR(-20006, 'Invalid country code: use 2 to 5 letters only');
  END IF;

  -- Layer 2: bind variable, so the value can never change the structure of the SQL
  EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM booking WHERE country_code = :cc'
    INTO p_count USING UPPER(p_country);
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE = -20006 THEN
      RAISE;
    END IF;
    RAISE_APPLICATION_ERROR(-20006, 'prc_search_bookings_by_country failed: ' || SQLERRM);
END prc_search_bookings_by_country;
/
SHOW ERRORS

The output where:

<img width="508" height="429" alt="image" src="https://github.com/user-attachments/assets/1c3f3eb3-0fac-4cf3-a7f2-4d6b61fa5a3f" />


And we granted succeefully:

GRANT EXECUTE ON prc_search_bookings_by_country TO r_luxe_employee;




## Test sql Injection

SET SERVEROUTPUT ON SIZE UNLIMITED
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb_name, SYS_CONTEXT('USERENV','SESSION_USER') AS db_user,
       TO_CHAR(SYSDATE,'YYYY-MM-DD HH24:MI:SS') AS run_time FROM dual;

DECLARE
  v_pass PLS_INTEGER := 0;
  v_fail PLS_INTEGER := 0;
  v_last_msg VARCHAR2(500);
  v_count NUMBER;
  v_country booking.country_code%TYPE;
  v_expected PLS_INTEGER;
  v_total PLS_INTEGER;
  c_attack CONSTANT VARCHAR2(50) := 'XXX'' OR ''1''=''1';        -- the text an attacker would type

  PROCEDURE report (p_id IN VARCHAR2, p_what IN VARCHAR2, p_expected IN VARCHAR2, p_actual IN VARCHAR2) IS
  BEGIN
    IF NVL(p_expected, '~') = NVL(p_actual, '~') THEN
      v_pass := v_pass + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,66) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' PASS');
    ELSE
      v_fail := v_fail + 1;
      DBMS_OUTPUT.PUT_LINE(RPAD(p_id,4) || RPAD(p_what,66) || ' expected=' || RPAD(p_expected,10) || ' actual=' || RPAD(NVL(p_actual,'NULL'),10) || ' FAIL');
    END IF;
    IF p_actual LIKE 'ORA-%' AND v_last_msg IS NOT NULL THEN
      DBMS_OUTPUT.PUT_LINE('       message shown to the user: ' || v_last_msg);
    END IF;
  END report;

  FUNCTION safe (p_country IN VARCHAR2) RETURN VARCHAR2 IS
  BEGIN
    v_last_msg := NULL;
    prc_search_bookings_by_country(p_country, v_count);
    RETURN TO_CHAR(v_count);
  EXCEPTION WHEN OTHERS THEN
    v_last_msg := SQLERRM;  RETURN 'ORA-' || ABS(SQLCODE);
  END safe;

  FUNCTION unsafe (p_country IN VARCHAR2) RETURN VARCHAR2 IS
  BEGIN
    v_last_msg := NULL;
    prc_demo_search_unsafe(p_country, v_count);
    RETURN TO_CHAR(v_count);
  EXCEPTION WHEN OTHERS THEN
    v_last_msg := SQLERRM;  RETURN 'ORA-' || ABS(SQLCODE);
  END unsafe;
BEGIN
  SELECT MIN(country_code) INTO v_country FROM booking;
  SELECT COUNT(*) INTO v_expected FROM booking WHERE country_code = v_country;
  SELECT COUNT(*) INTO v_total FROM booking;

  DBMS_OUTPUT.PUT_LINE('Attack text typed by the attacker: ' || c_attack);
  report('I01','SAFE search, normal country code ' || v_country, TO_CHAR(v_expected), safe(v_country));
  report('I02','SAFE search, edge: valid code that has no bookings (ZZZ)', '0', safe('ZZZ'));
  report('I03','SAFE search, lower-case code is accepted (same count)', TO_CHAR(v_expected), safe(LOWER(v_country)));
  report('I04','SAFE search, invalid: NULL', 'ORA-20006', safe(NULL));
  report('I05','SAFE search, INJECTION ATTEMPT is rejected', 'ORA-20006', safe(c_attack));
  report('I06','SAFE search, another attempt: semicolon and DROP', 'ORA-20006', safe('PRT; DROP TABLE booking'));
  report('I07','UNSAFE demo, normal code works the same', TO_CHAR(v_expected), unsafe(v_country));
  report('I08','UNSAFE demo: the injection WORKS (returns every booking)', TO_CHAR(v_total), unsafe(c_attack));
  DBMS_OUTPUT.PUT_LINE('       I08 proves why concatenating input into SQL is dangerous: the attacker saw all ' || v_total || ' rows.');

  DBMS_OUTPUT.PUT_LINE('---------------------------------------------');
  DBMS_OUTPUT.PUT_LINE('Tests passed: ' || v_pass || '   failed: ' || v_fail);
END;
/

The output is successful tested:


<img width="623" height="424" alt="image" src="https://github.com/user-attachments/assets/b47554f0-4057-478d-a9db-dfdd6fcc2fdf" />


Where is dynamic SQL used in my code? 

COLUMN name FORMAT A34
COLUMN text FORMAT A70
SELECT name, type, line, TRIM(text) AS text
FROM user_source
WHERE UPPER(text) LIKE '%EXECUTE IMMEDIATE%' AND type IN ('PROCEDURE','FUNCTION','PACKAGE BODY','TRIGGER')
ORDER BY name, line;

The output where:

<img width="682" height="404" alt="image" src="https://github.com/user-attachments/assets/41eb9c7f-d5c7-4723-8bf1-f67c791ce510" />


The vulnerable demo is removed now that the demonstration is done using this code


DROP PROCEDURE prc_demo_search_unsafe;

the output:

<img width="680" height="438" alt="image" src="https://github.com/user-attachments/assets/f77f8742-2c43-496b-b1b0-d2494b9702b4" />



To show prc search bookings by country it's status using this codes


SELECT object_name, status FROM user_objects WHERE object_name LIKE 'PRC\_%SEARCH%' ESCAPE '\' ORDER BY object_name;

The ouput:

<img width="682" height="421" alt="image" src="https://github.com/user-attachments/assets/d3f36ea6-bb4a-4dfd-87e2-eca74b2b5654" />


## Perfomance Using my TKPROF output

## Firstly I Opened the test clock and mark the trace file using this codes:

EXEC pkg_luxestay_clock.set_test_date(DATE '2026-12-19');
ALTER SESSION SET TRACEFILE_IDENTIFIER = 'LUXE_ARLENE';

## Secondly Trace create_booking I used codes bellow:

ALTER SESSION SET EVENTS '10046 trace name context forever, level 12';

DECLARE
  v_id NUMBER;
BEGIN
  pkg_luxestay_booking.create_booking(
    'City Hotel', DATE '2027-01-10', 2, 3, 2, 0, 0, 100,
    'A', 'Direct', 'Direct', 'Transient', 'No Deposit', 'BB', v_id);
  DBMS_OUTPUT.PUT_LINE('New booking: ' || v_id);
END;
/

ALTER SESSION SET EVENTS '10046 trace name context off';

## Thirdly race cancel_booking codes used:

ALTER SESSION SET EVENTS '10046 trace name context forever, level 12';

DECLARE
  v_msg VARCHAR2(200);
BEGIN
  pkg_luxestay_booking.cancel_booking(<NEW_ID>, v_msg);
  DBMS_OUTPUT.PUT_LINE(v_msg);
END;
/

## 4th Stop the trace and clean up


ALTER SESSION SET EVENTS '10046 trace name context off';
ROLLBACK;
EXEC pkg_luxestay_clock.clear_test_date;

and after Find the trace file using this code:

SELECT value FROM v$diag_info WHERE name = 'Default Trace File';

This is the trace location as an output:

C:\ORACLE_21C\diag\rdbms\orcl\orcl\trace\orcl_ora_16688_LUXE_ARLENE2.trc




## SQL Trace and TKPROF: create_booking vs prc_adjust_adr

## 1. some screenshot
TKPROF OF CREATING BOOKING
<img width="952" height="479" alt="image" src="https://github.com/user-attachments/assets/310b9da5-e88f-4b69-80d0-fd1f44436deb" />

TKPROF OF UPDATE

<img width="567" height="455" alt="TKPROF Update" src="https://github.com/user-attachments/assets/fcbabcff-ebad-41d1-b8d5-88fd41789e58" />


## 2. Files in this folder

| File | Description |
|---|---|
| `luxe_trace_create_adjust.trc` | Raw trace file produced by Oracle (copy of `..._LUXE_ARLENE4.trc`) |
| `luxe_tkprof_create_adjust.txt` | TKPROF report: the readable version of the raw trace |
| `README.md` | This document |

## 3. How the trace was produced

Run as `ARLENE_ADMIN` in a fresh session. The test clock is set to a Saturday, because the weekday rule (Phase VI triggers) blocks changes to bookings on working days.

```sql
SET SERVEROUTPUT ON
EXEC pkg_luxestay_clock.set_test_date(DATE '2026-12-19');          -- a Saturday
ALTER SESSION SET TRACEFILE_IDENTIFIER = 'LUXE_ARLENE4';
ALTER SESSION SET EVENTS '10046 trace name context forever, level 12';

DECLARE
  v_id  NUMBER;
  v_old NUMBER;
  v_new NUMBER;
BEGIN
  -- Transaction 1
  pkg_luxestay_booking.create_booking(
    'City Hotel', DATE '2027-01-10', 2, 3, 2, 0, 0, 100,
    'A', 'Direct', 'Direct', 'Transient', 'No Deposit', 'BB', v_id);
  DBMS_OUTPUT.PUT_LINE('Created booking: ' || v_id);

  -- Transaction 2
  prc_adjust_adr(v_id, 10, v_old, v_new);
  DBMS_OUTPUT.PUT_LINE('Price changed from ' || v_old || ' to ' || v_new);
END;
/

ALTER SESSION SET EVENTS '10046 trace name context off';
ROLLBACK;                                                          -- nothing is kept
EXEC pkg_luxestay_clock.clear_test_date;

SELECT value FROM v$diag_info WHERE name = 'Default Trace File';   -- path of the trace file
```

Output of the run:

```
Created booking: 119373
Price changed from 100 to 90
```

The `ROLLBACK` at the end means the test booking is not kept in the database.

The report was produced from the Windows command line:

```
tkprof luxe_trace_create_adjust.trc luxe_tkprof_create_adjust.txt sys=no sort=exeela
```

| Option | Meaning |
|---|---|
| `sys=no` | Leave out Oracle's own internal (SYS) statements |
| `sort=exeela` | Sort the statements by elapsed time spent in execute |

## 4. How to read a TKPROF block

| Column | Meaning |
|---|---|
| `call` | The phase: **Parse** (prepare the statement), **Execute** (run it), **Fetch** (return rows to the caller) |
| `count` | How many times the phase happened |
| `cpu` / `elapsed` | Seconds of CPU and of wall-clock time |
| `disk` | Blocks read from disk |
| `query` | Blocks read in consistent mode (reading data) |
| `current` | Blocks read in current mode (blocks that are being changed) |
| `rows` | Rows processed |

## 5. Results

### 5.1 Transaction 1: `INSERT INTO BOOKING` (from `create_booking`)

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---:|---:|---:|---:|---:|---:|---:|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 1 | 0.00 | 0.01 | 0 | 1 | 43 | 1 |
| Fetch | 0 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| **total** | **2** | **0.00** | **0.01** | **0** | **1** | **43** | **1** |

- Plan: `LOAD TABLE CONVENTIONAL BOOKING` (a plain row insert), time = 14,881 µs
- Misses in library cache during parse: 0
- Wait event: `Disk file operations I/O`, 1 wait (0.00 s)
- Recursive depth: 1 (the statement runs inside a PL/SQL package)

### 5.2 Transaction 2: `UPDATE BOOKING SET ADR` (from `prc_adjust_adr`)

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---:|---:|---:|---:|---:|---:|---:|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 1 | 0.00 | 0.00 | 0 | 2 | 1 | 1 |
| Fetch | 0 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| **total** | **2** | **0.00** | **0.00** | **0** | **2** | **1** | **1** |

- Plan: `UPDATE BOOKING` using `INDEX UNIQUE SCAN PK_BOOKING`, time = 324 µs
- Misses in library cache during parse: 1 and during execute: 1 (first run of this statement in the fresh session)
- Recursive depth: 1 (the statement runs inside a stored procedure)

Before the update, the procedure also locks the booking row with this statement:

```sql
SELECT B.ADR, RS.STATUS_NAME
  FROM BOOKING B JOIN RESERVATION_STATUS RS ON RS.STATUS_ID = B.STATUS_ID
 WHERE B.BOOKING_ID = :B1
   FOR UPDATE OF B.ADR
```

Its plan line shows 5 consistent reads (`cr=5`) and 43 µs.

## 6. Comparison

| Measure | Transaction 1: `INSERT INTO BOOKING` | Transaction 2: `UPDATE BOOKING SET ADR` |
|---|---|---|
| Parse / Execute / Fetch (count) | 1 / 1 / 0 | 1 / 1 / 0 |
| Rows processed | 1 | 1 |
| `query` (consistent reads) | 1 | 2 |
| `current` (blocks changed) | **43** | **1** |
| CPU | 0.00 s | 0.00 s |
| Elapsed (call table) | 0.01 s | 0.00 s |
| Time in the plan line | **14,881 µs** | **324 µs** |
| Access path | `LOAD TABLE CONVENTIONAL` | `INDEX UNIQUE SCAN PK_BOOKING` |
| Wait events | 1 × `Disk file operations I/O` | none |
| Library cache miss at parse | 0 | 1 |

## 7. What the numbers show

1. **Parse, execute and fetch counts are the same.** Each statement is parsed once and executed once, and neither fetches rows (Fetch = 0), because an INSERT and an UPDATE return nothing to the caller. The difference between the two transactions is therefore not in the counts but in the work done inside the execute step.
2. **An insert changes far more blocks than an update.** The INSERT changed **43** blocks in current mode, and the UPDATE changed **1**. A new booking row is written to the table, and an entry must be added to every index on `booking` (the primary key plus 16 secondary indexes created in Phase IV), with undo recorded for each. The UPDATE changes only the `adr` column, and `adr` is not part of any index, so only the table block is touched.
3. **The insert took longer.** Time in the plan line was about 14.9 ms for the INSERT and about 0.3 ms for the UPDATE. Part of the insert time is the single `Disk file operations I/O` wait, which comes from running in a **fresh** session (first use of the table and index blocks). An earlier, warm run of the same insert took about 2.6 ms, so 14.9 ms should be read as a first-run cost and not as the normal cost.
4. **The update uses the primary key.** `INDEX UNIQUE SCAN PK_BOOKING` finds the one booking with 2 consistent reads. No full table scan is needed, and the cost does not grow when the table grows.
5. **Bind variables are used.** The SQL text contains `:B1`, `:B2` and so on instead of literal values. Oracle can therefore reuse the parsed statement for every booking, which reduces parsing work and also protects against SQL injection (see the Phase VI SQL injection demo).
6. **Row locking is explicit.** `prc_adjust_adr` locks the booking with `SELECT ... FOR UPDATE OF B.ADR` before changing it, so two users cannot change the same price at the same time. The locking select is cheap (43 µs).
7. **The trade-off of the indexes.** The Phase IV indexes make reports and joins fast, but they make every insert more expensive. For a booking system that is read much more often than it is written, this trade-off is acceptable. A bulk load would need a different approach (load first, create indexes afterwards, as was done for the staging load).

## 8. Notes and limitations

- Only one execution of each statement was traced, so the timings are indicative, not an average. CPU and elapsed values below 0.01 s show as `0.00`, which is why the plan-line times (in microseconds) are given as well.
- The numbers depend on the laptop, the cache state and the session. Another run gives slightly different timings, and the first run in a session is usually the slowest.
- `create_booking` also inserts three rows into `booking_occupancy` (adult, child and baby counts). That statement is in the report but is not part of the comparison above.
- A first attempt to trace `cancel_booking` as the second transaction did not record the cancel statements in the trace, so `prc_adjust_adr` was used instead. This is why the earlier trace attempts are not kept in this folder.
- No real data was changed: the test clock was set to a Saturday so the weekday rule allowed the change, and the transaction was rolled back afterwards.
- No passwords or connection secrets are stored in these files.

# Phrase VII: Innovation: LuxeStay VIP & Loyalty Desk

| | |
|---|---|
| **Student** | NSENGIYUMVA CYUZUZO Arlene |
| **Student ID** | 20252SEN280 |
| **Group** | mon |
| **Project** | LuxeStay Hotel (Hotel Bookings) |
| **PDB** | `MON_20252SEN280_ARLENE_LUXE_DB` |
| **Innovation option** | VIP Guest Recognition and Loyalty Rewards (named in the Phase 0 proposal), built as a **user interface** plus an **analytics dashboard** |

## 1. What it does

A web application in the browser, connected live to the Oracle PDB. People use it instead of SQL Developer.

| Screen | Who sees it | What it does |
|---|---|---|
| **VIP & Loyalty** | employee and viewer | KPIs, bookings per membership tier (Bronze, Silver, Gold, Platinum), tiers per hotel, the list of guests to recognise first, filters by hotel, tier and status, and a CSV download |
| **Booking desk** | employee only | Creates and cancels bookings **by calling the PL/SQL package** `pkg_luxestay_booking`, shows today's rule status (`fn_day_status`), and checks a membership level (`fn_loyalty_tier`) |
| **Audit and rules** | viewer only | Denied and allowed attempts per user per day, the last 50 audit rows, and the public holidays of the next month |

How the proposal's innovation is covered:

| Proposal wording | Delivered by |
|---|---|
| Recognizes returning guests | `is_repeated_guest` and `previous_bookings_not_canceled` from the data, shown in the guest list |
| Assigns membership levels | `fn_loyalty_tier` (Phase V): 2 earlier stays Silver, 5 Gold, 10 Platinum |
| Calculates loyalty points | `fn_loyalty_points` (new): 1 point per 10 of stay value, 0 for canceled bookings |
| Manages reward redemption | **Future work** (see section 9): the dataset has no guest identity or reward tables yet |

## 2. Tool and versions

| Item | Version |
|---|---|
| Python | 3.10 or newer |
| Streamlit | 1.52 or newer (tested with 1.68) |
| python-oracledb (thin mode, no Oracle Client needed) | 2.0 or newer (tested with 26.2) |
| pandas | 2.0 or newer |
| Database | Oracle 21c EE, PDB `MON_20252SEN280_ARLENE_LUXE_DB` |

Why Streamlit: it needs no server setup, the screens are simple to use, it is written in Python, and it connects to Oracle in a few lines.

## 3. Files in this folder

| File | Purpose |
|---|---|
| `01_innovation_objects.sql` | Creates `fn_loyalty_points`, the views `vw_vip_loyalty`, `vw_audit_summary`, `vw_audit_recent`, and the grants. Run as `ARLENE_ADMIN` |
| `02_test_innovation_objects.sql` | Tests of the function and the view. Every line must say PASS |
| `app.py` | The Streamlit application |
| `requirements.txt` | Python packages |
| `.streamlit/config.toml` | Colours of the app |
| `.gitignore` | Keeps `.venv`, `.env` and secrets out of GitHub |
| `screenshots/` | Evidence that the tool works on the PDB (see section 7) |

## 4. How to connect it to the PDB and run it

Nothing below contains a real password. Use `<your_password>` as the placeholder.

**Step 1: database objects (once).** In SQL Developer, connected as `ARLENE_ADMIN`, run the Phase VI script `plsql/triggers/10_security_roles_users.sql` first if the roles and users do not exist yet, then:

```sql
@innovation/01_innovation_objects.sql
@innovation/02_test_innovation_objects.sql
```

**Step 2: install Python packages (once).** Open a Command Prompt in the `innovation` folder:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**Step 3: start the app.**

```
streamlit run app.py
```

The browser opens `http://localhost:8501`.

**Step 4: sign in** with an Oracle user and its password, for example `luxe_employee` / `<your_password>`.

The connection string defaults to `localhost:1521/mon_20252sen280_arlene_luxe_db`. If your listener is different, set it before starting:

```
set LUXE_DSN=localhost:1521/<your_service_name>
```

## 5. Security

| Question | Answer |
|---|---|
| Where is the password? | Nowhere in the code or the repository. The person types it on the sign-in screen, and it is used only to open the session. |
| Which database user does the app use? | The one who signs in. The app never uses `ARLENE_ADMIN` or `SYS`. |
| Who decides what a user can do? | The database (roles from Phase VI), not the app. `luxe_nobody` can connect to Oracle but the app refuses it because it has neither role. |
| Can the app bypass the PL/SQL rules? | No. The booking desk only **calls** `pkg_luxestay_booking.create_booking` and `cancel_booking`. The employee has no `INSERT`, `UPDATE` or `DELETE` right on any table, so the app could not write to a table even if it tried. |
| Does the weekday and holiday rule still apply? | Yes. On a weekday the app shows `DENIED: INSERT on BOOKING is not allowed on a weekday...`, the transaction is rolled back, and the denied attempt is still saved in `audit_log` (autonomous transaction). |
| Can a user read the audit log table? | No. The viewer reads only two read-only views (`vw_audit_summary`, `vw_audit_recent`). The table `AUDIT_LOG` stays readable by the owner only. |
| SQL injection | Every value is sent as a **bind variable** (`:h0`, `:t0`, `:id`, `:n`). The only name placed in SQL text is the schema, and it is checked against the pattern `[A-Z][A-Z0-9_$#]{0,29}` first. |
| Test clock | `pkg_luxestay_clock` is not granted to any app user, so nobody can fake the date through the app. |

## 6. Live demonstration script (about 3 minutes)

| Step | Action | What the audience sees |
|---:|---|---|
| 1 | Sign in as `luxe_viewer` | Two screens only: VIP & Loyalty and Audit and rules |
| 2 | Open **VIP & Loyalty**, filter by hotel and by Gold and Platinum | Charts and the guest list change |
| 3 | Sign out, sign in as `luxe_employee` | The Booking desk appears; today's status says weekday |
| 4 | Create a booking | Red message `DENIED: INSERT on BOOKING is not allowed on a weekday...` |
| 5 | Sign out, sign in as `luxe_viewer`, open **Audit and rules** | The new DENIED row is in the last 50 attempts |
| 6 | Sign in as `luxe_nobody` | The app refuses: no right to use this application |
| 7 | Only on a Saturday or Sunday: create a booking | `Booking <number> was created` with its tier and points |

The allowed path can only run on a Saturday or a Sunday, because that is the business rule. The Phase VI test clock proves it for other days (it works in the owner's SQL Developer session only, by design).

## 7. Screenshots to add to `screenshots/`

## 7.1 objects_created
<img width="550" height="384" alt="Objects are valid" src="https://github.com/user-attachments/assets/1ebf7e98-3c50-41ee-853e-ff869c5bbbc2" />

## 7.2 test_innovation_objects

<img width="550" height="401" alt="Test innovation successful" src="https://github.com/user-attachments/assets/4eaf86ba-7322-40c6-9ff2-bc9ee5b3a760" />

## 7.3 The sign-in screen

<img width="490" height="470" alt="luxe_viewer Signing in" src="https://github.com/user-attachments/assets/af829a12-10b4-491f-9ac3-7cc98ef7f058" />

## 7.4 Dasboard

<img width="960" height="509" alt="image" src="https://github.com/user-attachments/assets/9fb8e2b0-69cd-402a-b925-172355a2961c" />


## 7.5 denied_booking

<img width="956" height="506" alt="Denial to book in weekdays" src="https://github.com/user-attachments/assets/ddfa3b5a-fc68-4afe-8061-77304192b410" />
## Also changed the dashboard

<img width="956" height="508" alt="Increase of nbr due to denial" src="https://github.com/user-attachments/assets/95344da6-a5af-49e1-86c0-5ab278671cd4" />



## 7.6 audit_screen

<img width="960" height="508" alt="Viewer Audit" src="https://github.com/user-attachments/assets/a3d7a171-d805-4973-a252-755bbef7cbe2" />

## 7.7 nobody_refused

<img width="491" height="509" alt="Proof of security Nobody has no right" src="https://github.com/user-attachments/assets/a930e0c6-8a0e-421e-a64a-edbc2d2f965e" />


## 8. Data pipeline

The data pipeline shows the path of the data from the original Kaggle file to the final results that the manager sees. Each stage takes the output of the stage before it.

Here is my Data Pipeline:

[Data_pipeline_LuxeStay.pdf](https://github.com/user-attachments/files/36476254/Data_pipeline_LuxeStay.pdf)

### In one sentence

Raw hotel booking data is checked, cleaned, loaded into a well-designed Oracle database, protected by PL/SQL rules, and then shown to staff and managers in a simple web application.

### The 8 stages

| # | Stage | What happens | Result |
|---:|---|---|---|
| 1 | **Data source** | The Hotel Bookings dataset is taken from Kaggle. | 119,390 rows |
| 2 | **Quality and design** | The data is checked, then a sample is chosen. The tables are designed in 3NF so that nothing is repeated. | 1,000-row sample, ERD |
| 3 | **Database** | The Oracle 21c pluggable database is created with its own tablespaces for data, indexes and temporary work. | One PDB, 3 tablespaces |
| 4 | **Cleaning and loading** | The sample is loaded into a staging table first. Duplicates are removed, then the clean data is moved into the real tables. | 30 duplicates removed, 970 bookings, 2,910 occupancy rows |
| 5 | **Business logic** | PL/SQL functions, procedures and a package do the work: create, cancel and check in a booking, and calculate cost and loyalty tier. | Package `pkg_luxestay_booking` |
| 6 | **Rules, security and audit** | Triggers block changes on weekdays and holidays. Roles control who can do what. Every attempt, allowed or denied, is saved in the audit log. | Rules enforced, attempts recorded |
| 7 | **Innovation** | A web application connects to the live database. It shows VIP guests and loyalty points and lets staff create bookings through the PL/SQL package. | VIP and Loyalty Desk |
| 8 | **Final results** | Managers see booking tiers, loyalty points and the audit of denied and allowed attempts. | Dashboard and audit screen |

### Why the pipeline is designed this way

- **Staging first:** raw data never goes straight into the real tables. It is cleaned in a staging table, so bad rows cannot damage the final data.
- **Rules inside the database:** the weekday and holiday rule is written in PL/SQL and triggers, not in the application. Nobody can skip it, including the web application.
- **Everything is recorded:** the audit log keeps the user, date, table, operation and result of each attempt, even when it is denied.
- **Same source for every user:** the dashboard reads from views on the real tables, so the numbers always match the database.

### What the pipeline produces

- A clean and consistent database of 970 bookings and 2,910 occupancy rows.
- A booking process that follows the business rules every time.
- A full audit trail of allowed and denied attempts.
- A simple screen where staff recognise VIP guests and reward loyal guests.

## 9. Limits of this version

- The Kaggle data has no guest identity, so recognition is based on each booking's earlier-stay count, not on a guest account.
- The points rule (1 point per 10 of stay value) is a design choice made for this project.
- The booking desk creates and cancels bookings. Check-in and price adjustment stay available in SQL Developer.

## 10. Future work

- Add the guest, loyalty account, membership tier and reward tables from the proposal, and a `redeem_reward` procedure that the app calls.
- Send an email to the manager when a guest becomes Gold or Platinum (`DBMS_SCHEDULER` and `UTL_MAIL`).
- Put the app behind HTTPS with a connection pool for several users.
