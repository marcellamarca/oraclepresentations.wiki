AUTONOMOUS  DATASAFE  RACE ( 3 LAPS)


LAP 1 (PREPARE YOUR ENVIRONMENT)

****Task 1: Enable Oracle Data Safe in a region of your tenancy****

Enable Oracle Data Safe in a region of your tenancy. If Oracle Data Safe is already enabled in the desired region of your tenancy, or you are working in an Oracle-provided environment, you can skip this task.

1.	On the Oracle Cloud Infrastructure toolbar on the right, select the region of your tenancy in which you want to enable Oracle Data Safe. Usually, you leave your home region selected, for example, US East (Ashburn).

2.	From the navigation menu, select Oracle Database, and then Data Safe. The Overview page is displayed.

3.	Click Enable Data Safe and wait a couple of minutes for the service to enable. When it's enabled, a confirmation message is displayed in the upper-right corner.

### ****Task 2: Create a compartment****

Create a compartment for yourself in Oracle Cloud Infrastructure Identity and Access Management (IAM). From here on in, we refer to this compartment as "your compartment." If you have an existing compartment in your tenancy that you can use, you can skip this task.

1.	From the navigation menu, select Identity & Security, and then Compartments. The Compartments page in IAM is displayed.

2.	Click Create Compartment. The Create Compartment dialog box is displayed.

3.	Enter a name for your compartment: AutonomousRace 

4.	Enter a description for the compartment.

5.	Select a parent compartment.

6.	Click Create Compartment.


Task 3 : Provision an Autonomous Transaction Processing database

Create an Autonomous Transaction Processing (ATP) database in your compartment. Before proceeding, make sure that you have enough quota in your tenancy to create an (Always Free) Autonomous Database.

Note: If you plan to use an existing ATP database in your tenancy or you are using an Oracle-provided environment, you can skip this task.

1.	From the navigation menu, select Oracle Database, and then Autonomous Transaction Processing.
2.	In the Filters section on the left, make sure your workload type is Transaction Processing or All so that you can view your database listing after you create it.
3.	From the Compartment drop-down list, select your compartment. AutonomousRace
4.	Click Create Autonomous Database.
5.	On the Create Autonomous Database page, provide basic information for your database:
	Compartment - AutonomousRace

o	Display name - Enter a memorable name for the database for display purposes.
o	Database name - Enter a database name. It's important to use letters and numbers only, starting with a letter. The maximum length is 14 characters. Underscores are not supported.
o	Workload type - Select Transaction Processing. **
o	Deployment type - Leave Shared infrastructure selected. **
o	Always Free - Select this option by moving the slider to the right. **
o	Database version - Leave 19c selected. **
o	OCPU Count - You get 1 OCPU. **
o	Storage - You get 0.02TB of storage. **
o	Password and Confirm Password - Specify a password for the ADMIN database user and jot it down. The password must be between 12 and 30 characters long and must include at least one uppercase letter, one lowercase letter, and one numeric character. It cannot contain your username or the double quote (") character.

o	Access Type - Leave Secure access from everywhere selected. **
o	License Type - Leave License included selected.
6.	Click Create Autonomous Database. The Autonomous Database Details page is displayed.
7.	Wait a few minutes for your database instance to provision. The Autonomous Database details page is displayed. Wait for AVAILABLE to be displayed below the large ATP icon.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/a57f5872-3230-4e8d-befa-0ed7be8353fd)


Task 7: Access Oracle Database Actions

Database Actions provides a way for you to run SQL commands on your target database. The step-by-step instructions for accessing Database Actions are covered here. The labs simply say to "access the SQL worksheet in Database Actions." You can always refer back to these steps for help if needed.
1.	At the top of the Autonomous Database details page, click Database actions. A new browser tab is opened called Oracle Database Actions with Database Actions | Launchpad displayed at the top of the page.
o	If this page is not displayed, check that pop-up windows are allowed in your browser.
o	Keep this tab open throughout the workshop. If your session expires, you can always sign in again.
2.	If you are prompted to sign in to your target database, sign in as the ADMIN user.
o	If a tenancy administrator provided you an Autonomous Database, obtain the password from your tenancy administrator.
o	If you are using an Oracle-provided environment, enter the ADMIN password that was provided to you.
3.	In the Development section, click SQL.
4.	Close warning and help dialog boxes.
5.	Review the interface. Here are the ways that you use Database Actions during the workshop:



o	In the Navigator pane on the left, you select tables from the HCM1 schema on your target database.
o	On the Worksheet on the right, you run SQL commands and scripts.
o	On the Query Result and Script Output tabs at the bottom of the page, you review query results and output generated from running scripts.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/c6321a97-c55e-48dc-b680-1de1eb0268a4)

Task 8: Load sample data into your database
As the ADMIN user on the database, run the load-data-safe-sample-data_admin.sql SQL script to load sample data into your database. This script creates several tables with sample data that you can use to practice with the Oracle Data Safe features. It also generates database activity for the ADMIN user.



1.	Download the [load-data-safe-sample-data_admin.sql](https://objectstorage.us-ashburn-1.oraclecloud.com/p/AUKfPIGuTde04z4OnuaZN2EP0LxNl4hJWI2jZiTw23aWzSoa2_Byvs8OGPw20-dt/n/c4u04/b/livelabsfiles/o/security-library/load-data-safe-sample-data_admin.sql) script and open it in a text editor, such as NotePad.
2.	Copy the entire script to the clipboard and paste it into the worksheet in Database Actions. The last line of the script is as follows:
select null as "End of script" from dual;
3.	On the toolbar, click the Run Script button and wait for the script to finish running. Don't worry if you see some error messages on the Script Output tab. These are expected the first time you run the script.
o	The script takes a few minutes to run.
o	In the bottom-left corner, the cog wheel may remain still for about a minute, and then it turns as the script is processed. The script output is displayed after the script is finished running.
o	The script ends with the message END OF SCRIPT.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/a3ee4533-d0d1-4fca-af86-9bc19db00f18)

4.	To ensure the sample data is loaded successfully, at the end of the script output, review the row count for each table in the HCM1 schema. The counts should be as follows:
o	COUNTRIES - 25 rows
o	DEPARTMENTS - 27 rows
o	EMPLOYEES - 107 rows
o	EMP_EXTENDED - 107 rows
o	JOBS - 19 rows
o	JOB_HISTORY - 10 rows
o	LOCATIONS - 23 rows
o	REGIONS - 4 rows
o	SUPPLEMENTAL_DATA - 149 rows
If your results are different than what is specified above, rerun the [load-data-safe-sample-data_admin.sql](https://objectstorage.us-ashburn-1.oraclecloud.com/p/VEKec7t0mGwBkJX92Jn0nMptuXIlEpJ5XJA-A6C9PymRgY2LhKbjWqHeB5rVBbaV/n/c4u04/b/livelabsfiles/o/data-management-library-files/load-data-safe-sample-data_admin.sql) script.
5.	Refresh Database Actions: Refresh the browser's page and then verify that the HCM1 schema is listed in the first drop-down list on the Navigator pane.
6.	Leave the SQL | Oracle Database Actions tab open because you return to it throughout this workshop. Return to the Autonomous Database | Oracle Cloud Infrastructure tab.


LAP 2 (REGISTER YOUR DATABASE)


Register an Autonomous Database with Oracle Data Safe
Introduction
To use a database with Oracle Data Safe, you first need to register it with Oracle Data Safe. A registered database is referred to as a target database in Oracle Data Safe.
Begin by exploring options for registering target databases, and then register your database using the wizard. Next, navigate to Oracle Data Safe and view the list of registered target databases to confirm that yours is listed. Explore Security Center, which is the central hub for Oracle Data Safe where you can access Security Assessment, User Assessment, Data Discovery, Data Masking, Activity Auditing, Alerts, and the Oracle Data Safe dashboard.
Estimated Lab Time: 10 minutes
Objectives
In this lab, you will:
•	Explore target database registration options
•	Register your database with Oracle Data Safe using the wizard
•	Access Oracle Data Safe and view your list of registered target databases

•	Explore Security Center
Prerequisites
This lab assumes you have:
•	Obtained an Oracle Cloud account
•	Prepared your environment for this workshop (see [Prepare Your Environment](https://oracle-livelabs.github.io/security/data-safe/workshops/paid/index.html?lab=prepare-environment&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598))
Assumptions
•	Your data values are most likely different than those shown in the screenshots.
•	Please ignore the dates for the data. Screenshots are taken at various times and may differ between labs and within labs.
Collapse All Tasks
Task 1: Explore target database registration options
You have three options for registering an Autonomous Database on Shared Infrastructure with secure access from everywhere:
•	Use the Register link on the Autonomous Database Details page (one-click method with no interaction).
•	Use the Autonomous Databases wizard on the Overview page for the Oracle Data Safe service (guided method with customization options).
•	Manually register your target database from the Registered Targets page (advanced method without guidance).

1.	Return to the Autonomous Database | Oracle Cloud Infrastructure browser tab. You last left off on the Autonomous Database details page.
If you navigated away from this page: From the navigation menu, select Oracle Database, and then Autonomous Transaction Processing. Select your compartment (if needed), and then click the name of your database.
2.	Scroll down the page, and then under Data Safe, notice that there is a Register option. Please don't click the link, and instead, lets view the other options.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/d1ff0a65-dc15-404e-a4d2-10560ddee113)


3.	From the navigation menu, select Oracle Database, and then Data Safe. The Overview page is displayed. On this page, there are wizards to register the following types of databases. For an Autonomous Database on Shared Infrastructure with secure access from everywhere, you use the Autonomous Databases wizard.
o	Autonomous Databases
o	Oracle Cloud Databases
o	Oracle On-Premises Databases
o	Oracle Databases on Compute
o	Oracle Cloud@Customer Databases

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/b7090dc3-ce9f-4e27-81c0-2cc836557887)

4.	Under Data Safe on the left, select Target Databases.
5.	On the right, click Register Database. From here, you can configure registration details. This method assumes that you have already completed the prerequisites.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/b486a11f-425f-4221-941e-378ca699ceb1)


6.	Click Cancel.

Task 2: Register your database with Oracle Data Safe using the wizard
To register a database other than an ATP database for this workshop, please follow the registration instructions specific for your database type in the Administering Oracle Data Safe guide. See the Learn More section at the bottom of this page.
1.	Click Register Database via Wizard.
The Overview page is displayed.

2.	On the Autonomous Databases tile, click Start Wizard.
The first page in the wizard called Select Database is displayed.
3.	From the first drop-down list, select your database. If needed, click Change Compartment, select your compartment, and then select your database.
4.	(Optional) Change the default display name for your target database. This name is displayed in your Oracle Data Safe reports.
5.	(Optional) Select a different compartment in which to save the target database. Usually you select the compartment in which your database resides.
6.	(Optional) Enter a description for your target database.
7.	Notice the message at the bottom of the page: The selected database is configured to be securely accessible from everywhere. Steps 2 ('Connectivity Option) and 3 ('Add Security Rule') are not necessary and will be skipped. If your database has a private IP address, you need to configure an Oracle Data Safe private endpoint and security rules.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/6c58e034-13ed-4d76-aa80-f612be155df7)

8.	Click Next.
9.	On the Review and Submit page, review the information. To make a change, you can return to the Select Database page.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/47174373-9e32-4e04-857c-34ed9f901c14)


10.	Click Register.
The Registration Progress page is displayed briefly, and then the Target Database Details page is displayed.
11.	Wait for the target database status to turn to ACTIVE, which means your target database is fully registered. Next, review the information and options provided on the page.
o	You can view/edit the target database name and description.
o	You can view the Oracle Cloud Identifier (OCID), when the target database was registered, the compartment name to where the target database was registered, the database type (Autonomous Database), and the connection protocol (TLS). The information varies depending on the target database type.

o	You have options to edit connection details (change the connection protocol), move the target database registration to another compartment, deregister the target database, and add tags.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/9b6cafc2-088f-4337-97a4-e8c07d4d13be)

Task 3: Access Oracle Data Safe and view your list of registered target databases
1.	In the breadcrumb at the top of the page, click Target Databases.
2.	Under List Scope, make sure your compartment is selected and deselect Include child compartments. Your registered target database is listed on the right.
o	A target database with an ACTIVE status means that it is currently registered with Oracle Data Safe.

o	A target database with a DELETED status means that it is no longer registered with Oracle Data Safe. The listing is removed 45 days after the target database is deregistered.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/9ba86f6e-358b-4920-a3e3-3af7229b8459)

Task 4: Explore Security Center
1.	In the breadcrumb at the top of the page, click Data Safe.
The Overview page is displayed.
2.	Under Security Center on the left, click Dashboard and review the dashboard. Scroll down to view all the charts. Make sure your compartment is selected under List Scope. Optionally, you can deselect Include child compartments so that the data in the dashboard reflects only the target databases in your compartment.
o	In Security Center, you can access all the Oracle Data Safe features, including the dashboard, Security Assessment, User Assessment, Data Discovery, Data Masking, Activity Auditing, and Alerts.

o	When you register a target database, Oracle Data Safe automatically creates a security assessment and user assessment for you. That's why the Security Assessment, User Assessment, Feature Usage, and Operations Summary charts in the dashboard already have data.
o	During registration, Oracle Data Safe also discovers audit trails on your target database. That's why the Audit Trails chart in the dashboard shows one audit trail with the status In Transition for your Autonomous Database. Later you start this audit trail to collect audit data into Oracle Data Safe.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/ca142c39-6cfc-4a80-a07d-4b1048201471)


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/fa75e647-3992-47ee-aea5-9c7dd06069b9)






