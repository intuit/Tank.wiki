![](images/TankLogo.gif)

[Contents](User_Guide)
| [Preface](User_Guide_Preface)
| [Introduction](User_Guide_Introduction)
| [Projects](User_Guide_Project)
| [Scripts](User_Guide_Script)
| [Filters](User_Guide_Filter)
| Datafiles
| [Functions](User_Guide_Functions)
| [Tools](User_Guide_Tools)
| [Users](User_Guide_User)
| [Admin](User_Guide_Admin)

Data Files 
=========

Data Files are external sources of data for your scripts. The lines will
get evenly divided up among the agents for use.

Clicking the `Data Files` tab takes the user to the main screen, which
lists all the previously created Data Files.

Currently, Intuit Tank supports data files with CSV (Comma Separated
Values), and XML format only. The data file is read into shared memory
only once, even if it is read by multiple virtual users. Usually you
will use one of the functions below only once in your script for each
file you load. The following two functions can be used in Intuit Tank to
read a file:

* `#{ioFunctions.getCSVData(COLUMN\_NUMBER)`

    This function is used to read a default data file associated with
    the project. A Data File is default if there is only one in a
    particular job.

* `#{ioFunctions.getCSVData('FILE\_NAME', COLUMN\_NUMBER)`

    This function can be used to read a specific data file when you have
    to read from multiple data files used for the same script or
    multiple scripts in a project (i.e. separate data files for personal
    information and login credentials).

> **Note**
>
> Column Number 0 represents the 1st column in the file.

> **Tip**
>
> It is important that all the user data files needed by your test
> script are added to your project.

Clicking on the magnify icon will allow you to see the contents of the
data file.

Uploading Data Files
====================

1.  In the Data Files Tab, click the Upload link to add data files. The
    Upload Data Files dialog box opens.

2.  From the Upload Data Files dialog box, click Choose to navigate to
    and select the data file(s) or zip archives to add to the project.
    If a zip archive is uploaded, Intuit Tank will recursively upload
    all files with the ".csv" extension.

3.  Click either Upload or the arrow next to the box to upload the data
    file. You can also click the cancel button if you choose not to
    upload the data file.
    
[Contents](User_Guide)
| [Preface](User_Guide_Preface)
| [Introduction](User_Guide_Introduction)
| [Projects](User_Guide_Project)
| [Scripts](User_Guide_Script)
| [Filters](User_Guide_Filter)
| Datafiles
| [Functions](User_Guide_Functions)
| [Tools](User_Guide_Tools)
| [Users](User_Guide_User)
| [Admin](User_Guide_Admin)
