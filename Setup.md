# 1. Project description
The project is a database system designed and implemented for an imaginary art
gallery called L’art pour L’art. It was created as a part of the Database
Programming course on Lodz University of Technology. The project was
developed with the help of git version control system and can be accessed via
GitHub.

## 1.1. Preparations
To start working on the project, one has to do four things:
* download project code from GitHub repository
* download Oracle SQL Developer IDE
* create and setup a new pluggable database
* run the scripts from the project, starting from first gallery_cre.sql
and then gallery_popul.sql files

## 1.2. Database setup
In order to properly execute scripts populating the database with tables,
procedures, functions etc. one has to first configure a pluggable database
instance. To achieve it, following steps should be taken.
1. Open command line
2. sqlplus / as sysdba;
3. If command is not recognized, move to Oracle_Database\bin folder and
repeat
4. Create a pluggable database from default seed and set up an admin user
CREATE PLUGGABLE DATABASE gallery ADMIN USER
gallery_admin IDENTIFIED BY [x] STORAGE (MAXSIZE 2G)
DEFAULT TABLESPACE gallerytab DATAFILE
'oracle\oradata\orcl\gallery\gallery01.dbf' SIZE 250M AUTOEXTEND
ON PATH_PREFIX = 'oracle\oradata\orcl\gallery'
3
FILE_NAME_CONVERT = ('oracle\oradata\orcl\pdbseed',
'oracle\oradata\orcl\gallery');
5. alter session set container = gallery; GRANT DBA TO gallery_admin;
6. Connect in SqlDeveloper using credentials created in previous steps
Username: gallery_admin Password: [x] hostname: localhost port: 1521
service_name: gallery
7. If database is closed: alter session set container = gallery; alter pluggable
database open;
After that, the database should be fully set up and ready for running the scripts
to populate it and start working on the project.