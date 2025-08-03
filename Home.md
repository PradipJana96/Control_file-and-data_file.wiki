Welcome to the Control_file-and-data_file wiki!
1)[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sys dba

SQL*Plus: Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Use SQL*Plus to execute SQL, PL/SQL and SQL*Plus statements.

Usage 1: sqlplus -H | -V

    -H		   Displays the SQL*Plus version and the
		   usage help.
    -V		   Displays the SQL*Plus version.

Usage 2: sqlplus [ [<option>] [{logon | /nolog}] [<start>] ]

  <option> is: [-AC] [-C <version>] [-F] [-L] [-M "<options>"] [-NOLOGINTIME]
	       [-R <level>] [-S]

    -AC 	   Enable Application Continuity.
    -C <version>   Sets the compatibility of affected commands to the
		   version specified by <version>.  The version has
		   the form "x.y[.z]".	For example, -C 10.2.0
    -F		   This option improves performance in general. It changes
		   the default values settings.
		   See SQL*Plus User's Guide for the detailed settings.
    -L		   Attempts to log on just once, instead of
		   reprompting on error.
    -M "<options>" Sets automatic HTML or CSV markup of output.  The options
		   have the form:
		   {HTML html_options|CSV csv_options}
		   See SQL*Plus User's Guide for detailed HTML and CSV options.
    -NOLOGINTIME   Don't display Last Successful Login Time.
    -R <level>	   Sets restricted mode to disable SQL*Plus commands
		   that interact with the file system.	The level can
		   be 1, 2 or 3.  The most restrictive is -R 3 which
		   disables all user commands interacting with the
		   file system.
    -S		   Sets silent mode which suppresses the display of
		   the SQL*Plus banner, prompts, and echoing of
		   commands.

  <logon> is: {<username>[/<password>][@<connect_identifier>] | / }
	      [AS {SYSDBA | SYSOPER | SYSASM | SYSBACKUP | SYSDG
	      | SYSKM | SYSRAC}] [EDITION=value]

    Specifies the database account username, password and connect
    identifier for the database connection.  Without a connect
    identifier, SQL*Plus connects to the default database.

    The AS SYSDBA, AS SYSOPER, AS SYSASM, AS SYSBACKUP, AS SYSDG,
    AS SYSKM and AS SYSRAC options are database administration privileges.

    <connect_identifier> can be in the form of Net Service Name
    or Easy Connect.

      @[<net_service_name> | [[//]Host[:Port]/<service_name>] |
	[[[protocol:]//]host1{,host12}[:port1]{,host2:port2}[/service_name]
	 [:server][/instance_name][?[parameter_name=value]
	 {&parameter_name=value}]]]

	<net_service_name> is a simple name for a service that resolves
	to a connect descriptor.

	Example: Connect to database using Net Service Name and the
		 database net service name is ORCL.

	   sqlplus myusername/mypassword@ORCL

	Host specifies the host name or IP address of the database
	server computer.

	Port specifies the listening port on the database server.

	<service_name> specifies the service name of the database you
	want to access.

	Example: Connect to database using Easy Connect and the
		 Service name is ORCL.

	   sqlplus myusername/mypassword@Host/ORCL

    The /NOLOG option starts SQL*Plus without connecting to a
    database.

    The EDITION specifies the value for Session Edition.


  <start> is: @<URL>|<filename>[.<ext>] [<parameter> ...]

    Runs the specified SQL*Plus script from a web server (URL) or the
    local file system (filename.ext) with specified parameters that
    will be assigned to substitution variables in the script.

When SQL*Plus starts, and after CONNECT commands, the site profile
(e.g. $ORACLE_HOME/sqlplus/admin/glogin.sql) and the user profile
(e.g. login.sql in the working directory) are run.  The files may
contain SQL*Plus commands.

Refer to the SQL*Plus User's Guide and Reference for more information.
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Aug 3 09:58:29 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup     
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  922746880 bytes
Database Buffers	  603979776 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
PROD	  READ WRITE

SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    2600582

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> show parameter controlfiles;
SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl
SQL> desc v$database;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 DBID						    NUMBER
 NAME						    VARCHAR2(9)
 CREATED					    DATE
 RESETLOGS_CHANGE#				    NUMBER
 RESETLOGS_TIME 				    DATE
 PRIOR_RESETLOGS_CHANGE#			    NUMBER
 PRIOR_RESETLOGS_TIME				    DATE
 LOG_MODE					    VARCHAR2(12)
 CHECKPOINT_CHANGE#				    NUMBER
 ARCHIVE_CHANGE#				    NUMBER
 CONTROLFILE_TYPE				    VARCHAR2(7)
 CONTROLFILE_CREATED				    DATE
 CONTROLFILE_SEQUENCE#				    NUMBER
 CONTROLFILE_CHANGE#				    NUMBER
 CONTROLFILE_TIME				    DATE
 OPEN_RESETLOGS 				    VARCHAR2(11)
 VERSION_TIME					    DATE
 OPEN_MODE					    VARCHAR2(20)
 PROTECTION_MODE				    VARCHAR2(20)
 PROTECTION_LEVEL				    VARCHAR2(20)
 REMOTE_ARCHIVE 				    VARCHAR2(8)
 ACTIVATION#					    NUMBER
 SWITCHOVER#					    NUMBER
 DATABASE_ROLE					    VARCHAR2(16)
 ARCHIVELOG_CHANGE#				    NUMBER
 ARCHIVELOG_COMPRESSION 			    VARCHAR2(8)
 SWITCHOVER_STATUS				    VARCHAR2(20)
 DATAGUARD_BROKER				    VARCHAR2(8)
 GUARD_STATUS					    VARCHAR2(7)
 SUPPLEMENTAL_LOG_DATA_MIN			    VARCHAR2(8)
 SUPPLEMENTAL_LOG_DATA_PK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_UI			    VARCHAR2(3)
 FORCE_LOGGING					    VARCHAR2(39)
 PLATFORM_ID					    NUMBER
 PLATFORM_NAME					    VARCHAR2(101)
 RECOVERY_TARGET_INCARNATION#			    NUMBER
 LAST_OPEN_INCARNATION# 			    NUMBER
 CURRENT_SCN					    NUMBER
 FLASHBACK_ON					    VARCHAR2(18)
 SUPPLEMENTAL_LOG_DATA_FK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_ALL			    VARCHAR2(3)
 DB_UNIQUE_NAME 				    VARCHAR2(30)
 STANDBY_BECAME_PRIMARY_SCN			    NUMBER
 FS_FAILOVER_MODE				    VARCHAR2(19)
 FS_FAILOVER_STATUS				    VARCHAR2(22)
 FS_FAILOVER_CURRENT_TARGET			    VARCHAR2(30)
 FS_FAILOVER_THRESHOLD				    NUMBER
 FS_FAILOVER_OBSERVER_PRESENT			    VARCHAR2(7)
 FS_FAILOVER_OBSERVER_HOST			    VARCHAR2(512)
 CONTROLFILE_CONVERTED				    VARCHAR2(3)
 PRIMARY_DB_UNIQUE_NAME 			    VARCHAR2(30)
 SUPPLEMENTAL_LOG_DATA_PL			    VARCHAR2(3)
 MIN_REQUIRED_CAPTURE_CHANGE#			    NUMBER
 CDB						    VARCHAR2(3)
 CON_ID 					    NUMBER
 PENDING_ROLE_CHANGE_TASKS			    VARCHAR2(512)
 CON_DBID					    NUMBER
 FORCE_FULL_DB_CACHING				    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_SR			    VARCHAR2(3)

SQL> select  CHECKPOINT_CHANGE# v$database;
select	CHECKPOINT_CHANGE# v$database
                                    *
ERROR at line 1:
ORA-00923: FROM keyword not found where expected


SQL> select CHECKPOINT_CHANGE# from v$database;

CHECKPOINT_CHANGE#
------------------
	   2587943

SQL> desc v$datafile_header;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE#						    NUMBER
 STATUS 					    VARCHAR2(7)
 ERROR						    VARCHAR2(18)
 FORMAT 					    NUMBER
 RECOVER					    VARCHAR2(3)
 FUZZY						    VARCHAR2(3)
 CREATION_CHANGE#				    NUMBER
 CREATION_TIME					    DATE
 TABLESPACE_NAME				    VARCHAR2(30)
 TS#						    NUMBER
 RFILE# 					    NUMBER
 RESETLOGS_CHANGE#				    NUMBER
 RESETLOGS_TIME 				    DATE
 CHECKPOINT_CHANGE#				    NUMBER
 CHECKPOINT_TIME				    DATE
 CHECKPOINT_COUNT				    NUMBER
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 NAME						    VARCHAR2(513)
 SPACE_HEADER					    VARCHAR2(40)
 LAST_DEALLOC_CHANGE#				    VARCHAR2(20)
 UNDO_OPT_CURRENT_CHANGE#			    VARCHAR2(40)
 CON_ID 					    NUMBER
 IS_SPARSE					    VARCHAR2(3)
 ENCRYPTED					    VARCHAR2(3)

SQL> select FILE#,CHECKPOINT_CHANGE#, from v$datafile_header;
select FILE#,CHECKPOINT_CHANGE#, from v$datafile_header
                                 *
ERROR at line 1:
ORA-00936: missing expression


SQL> select FILE# ,CHECKPOINT_CHANGE# from v$datafile_header;

     FILE# CHECKPOINT_CHANGE#
---------- ------------------
	 1	      2587943
	 3	      2587943
	 4	      2587943
	 7	      2587943

SQL> desc dba_data_files;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE_NAME					    VARCHAR2(513)
 FILE_ID					    NUMBER
 TABLESPACE_NAME				    VARCHAR2(30)
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 STATUS 					    VARCHAR2(9)
 RELATIVE_FNO					    NUMBER
 AUTOEXTENSIBLE 				    VARCHAR2(3)
 MAXBYTES					    NUMBER
 MAXBLOCKS					    NUMBER
 INCREMENT_BY					    NUMBER
 USER_BYTES					    NUMBER
 USER_BLOCKS					    NUMBER
 ONLINE_STATUS					    VARCHAR2(7)
 LOST_WRITE_PROTECT				    VARCHAR2(7)

SQL> col FILE_NAME for a60
SQL> select FILE_NAME,FILE_ID,TABLESPACE_NAME from dba_data_files;

FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf			      1
SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf			      3
SYSAUX

/u01/app/oracle/oradata/PROD/users01.dbf			      7
USERS


FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/undotbs01.dbf			      4
UNDOTBS1


SQL> set line 200 pages 200
SQL> l
  1* select FILE_NAME,FILE_ID,TABLESPACE_NAME from dba_data_files
SQL> r
  1* select FILE_NAME,FILE_ID,TABLESPACE_NAME from dba_data_files

FILE_NAME							FILE_ID TABLESPACE_NAME
------------------------------------------------------------ ---------- ------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf			      1 SYSTEM
/u01/app/oracle/oradata/PROD/sysaux01.dbf			      3 SYSAUX
/u01/app/oracle/oradata/PROD/users01.dbf			      7 USERS
/u01/app/oracle/oradata/PROD/undotbs01.dbf			      4 UNDOTBS1

SQL> select FILE# ,CHECKPOINT_CHANGE# from v$datafile_header;

     FILE# CHECKPOINT_CHANGE#
---------- ------------------
	 1	      2587943
	 3	      2587943
	 4	      2587943
	 7	      2587943

SQL> select CHECKPOINT_CHANGE# from v$database;

CHECKPOINT_CHANGE#
------------------
	   2587943
SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      10  209715200	   512		1 YES ACTIVE		     2587942 03-AUG-25	    2603265 03-AUG-25	       0
	 2	    1	      11  209715200	   512		1 NO  CURRENT		     2603265 03-AUG-25	 1.8447E+19		       0
	 3	    1	       9  209715200	   512		1 YES INACTIVE		     2486734 28-JUL-25	    2587942 03-AUG-25	       0

SQL> alter system switch logfile:
  2  ;
alter system switch logfile:
                           *
ERROR at line 1:
ORA-00933: SQL command not properly ended


SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      10  209715200	   512		1 YES INACTIVE		     2587942 03-AUG-25	    2603265 03-AUG-25	       0
	 2	    1	      11  209715200	   512		1 YES ACTIVE		     2603265 03-AUG-25	    2603453 03-AUG-25	       0
	 3	    1	      12  209715200	   512		1 NO  CURRENT		     2603453 03-AUG-25	 1.8447E+19		       0

SQL> select * from v$logfile;

    GROUP# STATUS  TYPE
---------- ------- -------
MEMBER
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
IS_	CON_ID
--- ----------
	 3	   ONLINE
/u01/app/oracle/oradata/PROD/redo03.log
NO	     0

	 2	   ONLINE
/u01/app/oracle/oradata/PROD/redo02.log
NO	     0

	 1	   ONLINE
/u01/app/oracle/oradata/PROD/redo01.log
NO	     0

SQL>  col member for a60
SQL> r
  1* select * from v$logfile

    GROUP# STATUS  TYPE    MEMBER							IS_	CON_ID
---------- ------- ------- ------------------------------------------------------------ --- ----------
	 3	   ONLINE  /u01/app/oracle/oradata/PROD/redo03.log			NO	     0
	 2	   ONLINE  /u01/app/oracle/oradata/PROD/redo02.log			NO	     0
	 1	   ONLINE  /u01/app/oracle/oradata/PROD/redo01.log			NO	     0
