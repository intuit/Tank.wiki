![](images/TankLogo.gif)

[Contents](User_Guide)
| [Preface](User_Guide_Preface)
| [Introduction](User_Guide_Introduction)
| [Projects](User_Guide_Project)
| [Scripts](User_Guide_Script)
| [Filters](User_Guide_Filter)
| [Datafiles](User_Guide_Datafile)
| [Functions](User_Guide_Functions)
| [Tools](User_Guide_Tools)
| Users
| [Admin](User_Guide_Admin)

Users and Groups
================

Intuit Tank uses user roles to dictate which users can perform a given
action. The administrator determines which roles are assigned to which
users via the Admin section. The default role assigned to users is
"User" but each Intuit Tank user may have more than one role.

Assigning Groups
================

See [Administration](#admin) section.

Roles
=====

* Guest

    "Guest" is a default role assigned to all users. Guests are capable
    of viewing any type of entity on Intuit Tank, however they are
    unable to create or edit any entities.

* User

    "User" is another default role assigned to all users. Users can
    create `Scripts`, `Projects`, `Filters`, and `Filter Groups`, as
    well as upload `Data Files`; however, Users may only edit entities
    of which they are the owner.

* Project Manager

    Intuit Tank users with the "Project Manager" role are responsible
    for maintaining Intuit Tank `Projects`. While they are unable to
    create `Scripts` or `Filters/Filter Groups`, they have the ability
    to make edits to other users' `Projects` as well as control that
    `Project's` Job Queue.

* Script Manager

    Intuit Tank users with the "Script Manager" role are responsible for
    upkeep of `Scripts`, `Filters`, and `Filter Groups`. Script Managers
    are unable to create `Projects` or control jobs; however, they have
    permission to edit other users' `Scripts` and
    `Filters/Filter Groups`.

* Job Manager

    Intuit Tank users with the "Job Manager" role are responsible for
    controlling jobs in the Agent Tracker/Job Queue. For example, they
    can choose to `run` or `delete` a job in the Job Queue, however,
    they may not create or edit the `Project`.

Permissions
===========

### Projects

  *Member Role*     | *Create*   | *Delete*   | *Modify*   | *Read*
  ----------------- | ---------- | ---------- | ---------- | --------
  Guest             | NO         | NO         | NO         | YES
  User              | YES        | NO         | NO         | YES
  Script Manager    | NO         | NO         | NO         | YES
  Project Manager   | YES        | YES        | YES        | YES
  Job Manager       | NO         | NO         | NO         | YES


### Scripts

  *Member Role*     | *Create*   | *Delete*   | *Modify*   | *Read*
  ----------------- | ---------- | ---------- | ---------- | --------
  Guest             | NO         | NO         | NO         | YES
  User              | YES        | NO         | NO         | YES
  Script Manager    | YES        | YES        | YES        | YES
  Project Manager   | NO         | NO         | NO         | YES
  Job Manager       | NO         | NO         | NO         | YES

### Filters

  *Member Role*     | *Create*   | *Delete*   | *Modify*   | *Read*
  ----------------- | ---------- | ---------- | ---------- | --------
  Guest             | NO         | NO         | NO         | YES
  User              | YES        | NO         | NO         | YES
  Script Manager    | YES        | YES        | YES        | YES
  Project Manager   | NO         | NO         | NO         | YES
  Job Manager       | NO         | NO         | NO         | YES

### Data Files

  *Member Role*     | *Create*   | *Delete*   | *Modify*   | *Read*
  ----------------- | ---------- | ---------- | ---------- | --------
  Guest             | NO         | NO         N/A        | YES
  User              | YES        | NO         N/A        | YES
  Script Manager    | YES        | YES        N/A        | YES
  Project Manager   | YES        | YES        N/A        | YES
  Job Manager       | NO         | NO         N/A        | YES


[Contents](User_Guide)
| [Preface](User_Guide_Preface)
| [Introduction](User_Guide_Introduction)
| [Projects](User_Guide_Project)
| [Scripts](User_Guide_Script)
| [Filters](User_Guide_Filter)
| [Datafiles](User_Guide_Datafile)
| [Functions](User_Guide_Functions)
| [Tools](User_Guide_Tools)
| Users
| [Admin](User_Guide_Admin)