# Clemson (Machinery) Access Tracking System Undergraduate Project

The project is in development to create a more efficient way to operate a student space by automating the authentication process for a machine. The machine will only power on for someone who has permissions. Using CATS, facilities will be able to secure their machines by requiring students to provide credentials using their campus ID cards, and RFID card readers on machines/spaces.

# Users #

A user that is able to use CATS. User depends whether they are admin, student, faculty, or staff.
* Admin - an administrator that has permissions to all of the components of the system including web administration.
* Student - are groups between the class of freshman to graduate students as general users.
* Faculty/Staff - 
* Classification (Freshmen - Graduate Students, Faculty, Staff, Administrators)

# Admin #

A user that has permission to all of the components of CATS. This includes the SQL server, web administration, CATS product, and permission to add/remove users to use machines.

* Web Administration - a web-based platform that allows the administrator to add, delete, or modify a user in the database.
* Hardware - administrator will have access to CATS to check its status of hardware performance.
* Software - administrator will have access to the software part of CATS to check the bugs or quality of code.
* RFID - card reader for security and authentication and for use of CATS
* PIN - (optional) set of numbers for security and authentication

# Student | Faculty | Staff #

A user that is able to gain access to machines if they have the qualifications or permissions. To gain access to a machine, the user will have the following attributes:

* RFID - card reader for security and authentication
* PIN - (optional) set of numbers for security and authentication

* Two Factor Authentication #
The system will be able to give the users two factor authentication. The users will be able to put both their RFID card and a PIN, or they can just put their RFID card for approval to use the machines.

# CATS Execution #

A program will be executed and running in the background continuously unless turned off otherwise. The program will gain access to the following attributes:

* SQL - a database that will contain username, first/last name, PIN, password, campus ID, major, class, certification, authentication of machines, date of access, machine
* Twilio - a cloud communications platform for building SMS, Voice & Messaging applications on an API built for global scale. This will be used to notify Admins of events.

Return [Home](https://github.com/clemsonMakerspace/CATS/wiki)