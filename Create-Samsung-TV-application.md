{!toc}

# Creating Tizen web Application
To create a Web Application:

In the IDE, select **File > New > Tizen Web Project.**

 1. In the New Tizen Web Project window, select the project details :
    Location for application to save is predefined, which can be changed also.
  :::note 
**Naming conventions for Project Name :**
  1. The Tizen API names cannot be used as project names.
  2. The project name must be longer than 2 and shorter than 51
    characters.
  3. Project name is not case sensitive. It can contain alphabetes (a-z,
    A-Z), numbers (0-9) and only hyphen (-) Click on icon to change type
:::

![TizenWeb][1]
a. Select the project type.

:::caution 
**TV-SAMSUNG-PUBLIC-2.4 -> Basic Project** is recommended for general purpose.
:::

b. Write the name of project.

 2. Some templates allow developers to customize some part of the
    project. If the Next button is enabled, click it and customize
    project settings.
 3. Click **Finish**

# Creating Project from Predefined Type

## TV-2.4 Template
This template is for standard Tizen 2.4 profile project.

In this template, you can't use Samsung's additional features and APIs for Samsung Tizen TV (ex: AVPlay API)

We recommend to use **TV-SAMSUNG-PUBLIC-2.4** template to develop application for Samsung Tizen TV.
## TV-SAMSUNG-PUBLIC-2.4 Template
 -  **Basic Project** 
This template creates a simple Tizen app which you can launch
**main.js** file in this template includes keycode handling template. You can handle remote controller keys with it.
If you are Tizen app beginner, this template is recommended for most of the purposes.
![Basic project][2]

 -  **Caph3.0-Empty Template**
These templates creates project based on the CAPH 3.0.
CAPH is a Web UI framework for TV. Develop High Performance Web Application Easily and Quickly.
CAPH consist of below modules.

    - Key Navigation
    - Scrollable List and Grid
    - UI Components : Button, Radio Button, Toggle Button, Checkbox, Input, Dialog, Context Menu, Dropdown Menu
Refer to [here](/develop/extension-libraries/caph/) for more information about CAPH.  
   - Caph3.0-Empty Template for AngularJS
   - Caph3.0-Empty Template for jQuery

 - **Empty Project**
This template create one empty main.js file, basic icon.png, config.xml and empty index.html file.
If you want to start to develop app from scratch, this template is recommended.

 - **jQuery Application**
These templates are based on jQuery Mobile.
The application page header can be altered, body, and footer based on the following color themes :

     - jQuery-Master-Detail Application
   - jQuery-Multi-Page Application
   - jQuery-Navigation Application
   - jQuery-Single-Page Application

## Creating from Sample
There are 4 sample applications in SDK. See the structure and movement of application after creating project.

 - Analog Watch
 - MediaContent
 - OfflineClockImage
 - SystemInfo

![][3]

## Online Sample
If you have sample repository URL, you can get sample from online by **Online Sample** tab.

The repository for Samsung Tizen TV is now under preparing.
## User Template

Use a **User Template**, if custom template are available for applications.

To add new template, create a new folder including **project folder, description.xml, snapshot.png, tizen-app-template and tizen_blank_32.png** 

User templete directory is different for different OS. 

 - Window : C:\tizen-tv-sdk-data\ide\user-templates\web
 - Linux :  /home/${USER_NAME}/tizen-sdk-data/ide/user-templates/web

# Configuration Setting for Project

All configuration settings are made inside **config.xml** file. This file contains all information about application like features, app icon, Author of Application, app ID, package name, Required Tizen Version to Run etc.

To know more about configuration settings [Click Here](/develop/tutorials/app-fundamentals/configxml/)

## Add Privileges
Open the project in SDK and locate the 'config.xml' file on left side and double click it to open as shown below:
![][4]

Locate 'Privileges' tab and click to open. Click Add button on it.
![][5]

You can use internal options to search or select the listed privilegs.
![][6]

In "Privilege name" option, write privilege URL manually

![][7]

In 'File' option select privilege file (file contain extension.xml or .widlprocxml)
![][8]

To remove privileges, select the privilige to be removed and click 'Remove' button.
![][9]
# References
[Config.xml](/develop/tutorials/app-fundamentals/configxml/)

[Programming Tizen web app](/develop/getting-started/building-your-first-app/programming-tizen-web-app/)



  [1]: /media/1011/newtizenwebproject.png
  [2]: /media/1014/basicproject.png
  [3]: /media/1046/createfromsample.png
  [4]: /media/1047/previllage-1.jpg
  [5]: /media/1048/privilege-2.jpg
  [6]: /media/1049/previllage-3.jpg
  [7]: /media/1050/previllage-10.jpg
  [8]: /media/1051/previllage-7.jpg
  [9]: /media/1052/privilege-9.jpg










{!toc}


# Root directory of App project

From the main menu bar, select “File > Import....” The Import wizard opens.

![][1]

Select “Tizen > Tizen Project” and click Next.

![][2]

Click the radio button next to “Select root directory” and click the “Browse…” button on the following dialog.

![][3]

Select to root folder of app projects.

![][4]

If you have selected a root folder containing an entire Tizen Apps project, the project name will appear in the box below, already checked.

Select "Platform" and click "Finish" to perform the import.

If you want to copy app code to workspace, please select "Copy projects into workspace" option. It is not mandatory option.

![][5]

**[ Result ]**

![][6]

# Archive File (.wgt)

To import an Tizen Web App project from an archive file(.wgt), follow these steps.

From the main menu bar, select “File > Import....” The Import wizard opens.

![][7]

Select “Tizen > Tizen Project” and click Next.

![][8]

Click the radio button next to “Select archive file” and click the Browse button on the following dialog.

![][9]

Find the archive file(.wgt) on your hard disk. Click Open to select it.
![][10]

If you have selected an archive file(.wgt) containing an entire Tizen App project, the project name will appear in the box below, already checked.

Click Finish to perform the import.

![][11]

**[ Result ]**
![][12]


  [1]: /media/1054/01.png
  [2]: /media/1055/02.png
  [3]: /media/1056/03.png
  [4]: /media/1057/04.png
  [5]: /media/1058/05.png
  [6]: /media/1059/06.png
  [7]: /media/1060/01-1.png
  [8]: /media/1061/02-1.png
  [9]: /media/1062/07.png
  [10]: /media/1063/08-1.png
  [11]: /media/1064/09.png
  [12]: /media/1065/10-7.png