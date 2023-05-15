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



FINAL LAP 3 (TEST YOUR SKILLS WITH AUDIT)

Audit Database Activity

Introduction
In Oracle Data Safe, you can provision audit policies on your target databases and collect audit data into the Oracle Data Safe repository. There are basic, administrator, user, Oracle pre-defined, and custom audit policies, as well as audit policies designed to help your organization meet 

compliance standards. When you register a target database, Oracle Data Safe automatically creates an audit profile, audit policy, and audit trails relevant for the target database.
Start by reviewing the global settings in Oracle Data Safe. Then, review the audit profile, audit trail(s), and audit policy that are automatically created for your target database. Start audit data collection on your target database and provision a few audit policies. Analyze the audit events, view reports, create a custom audit report, and download the custom audit report as a PDF.
Estimated Lab Time: 20 minutes
Objectives
In this lab, you will:
•	Review the global settings for Oracle Data Safe
•	Review the audit profile for your target database
•	Review the audit policy for your target database
•	Review the audit trail(s) for your target database
•	View the quantity of audit records available on your target database for the discovered audit trail(s)
•	Start audit data collection
•	Review the Activity Auditing dashboard
•	Provision audit policies on your target database
•	Analyze the audit events for your target database
•	View the All Activity report
•	Create a custom audit report
•	Generate and download a custom audit report as a PDF
•	View the Audit Report History
•	Schedule your custom audit report
Task 1: Review the global settings for Oracle Data Safe
1.	Access the Overview page for Oracle Data Safe by clicking Data Safe in the breadcrumb at the top of the page.
2.	Under Data Safe, click Settings.
3.	Review the global settings.
o	Each regional Oracle Data Safe service in a tenancy has global settings for paid usage, online retention period, and archive retention period.
o	Global settings are applied to all target databases unless their audit profiles override them.
o	By default, paid usage is enabled for all target databases, the online retention period is set to the maximum value of 12 months, and the archive retention period is set to the minimum value of 0 months. Note that you cannot enable paid usage for a free trial account.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/3dd93807-df90-466e-8db6-0ce738385e90)


Task 2: Review the audit profile for your target database
1.	In the breadcrumb, click Data Safe.
2.	Under Security Center on the left, click Activity Auditing.
3.	Under Related Resources, click Audit Profiles.
4.	From the Compartment drop-down list under List Scope, make sure your compartment is selected.
5.	On the right, review the audit profile information about your target database, and then click your target database name to view more detail.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/504aed53-d988-43c7-a8ba-3bd462549adb)

6.	Review the details in the audit profile.
o	There are default settings for paid usage, online retention period, and offline retention period.
o	All initial audit profile settings for your target database are inherited from the global settings for Oracle Data Safe, but you can modify them here as needed.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/560cc932-778e-48c6-b167-0cb486c5881f)


Task 3: Review the audit trail(s) for your target database
1.	In the breadcrumb at the top of the page, click Activity Auditing.
2.	On the left under Related Resources, click Audit Trails.
3.	Under List Scope on the left, make sure your compartment is selected.
4.	Under Filters on the left, select your target database.
5.	On the right, review the audit trail(s) for your target database. Oracle Data Safe discovers one audit trail for an Autonomous Database called UNIFIED_AUDIT_TRAIL.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/d4e7178f-67c3-481f-a0c0-959bf99028aa)


6.	Click your target database name for one of the audit trails and review the information on the Audit Trail Details page. This is where you can manage audit data collection for the audit trail. Notice that the audit trail is currently inactive.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/204d17fd-3b5e-4294-8dfa-92ff0374cf74)

Task 4: Review the audit policy for your target database
1.	In the breadcrumb at the top of the page, click Activity Auditing.
2.	Under Related Resources, click Audit Policies.
3.	From the Compartment drop-down list on the left, make sure your compartment is selected.
4.	From the Target Databases drop-down list on the left, select your target database.
5.	On the right, review the information provided for your target database's audit policy. Notice that only the Additional Policies category has policies enabled, which is indicated by a green circle with a check mark. These are Oracle pre-defined policies that are enabled by default on an Autonomous Transaction Processing database.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/29c61190-8cc9-4ef2-afcf-82bf4fdf14b3)


6.	Click your target database name to view more detail on the Audit Policy Details page. Scroll down and review the list of audit policies available for your target database.
o	A grey circle means the audit policy is not yet provisioned on the target database. A green circle means the audit policy is provisioned.
o	You can choose to provision and enable any number of audit policies on your target database and set filters on users and roles.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/30c18ca7-ceea-42f9-9621-3d339fc4db28)

Task 5: View the quantity of audit records available on your target database for the discovered audit trail(s)
1.	In the breadcrumb at the top of the page, click Activity Auditing.
2.	On the left under Related Resources, click Audit Profiles.
3.	From the Compartment drop-down list on the left, make sure your compartment is selected.
4.	From the Target Databases drop-down list on the left, select your target database.
5.	On the right, click the name of your target database.
6.	Scroll down to the Compute Audit Volume section, and click Available on Target Database.
The Compute Available Volume dialog box is displayed.
7.	For the start date, click the calendar widget and select the current date at 00:00 UTC. You select the current date because your target database is brand new.
8.	From the Trail Locations drop-down list, select UNIFIED_AUDIT_TRAIL.
9.	Click Compute and wait for Oracle Data Safe to calculate the available audit volume.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/415ed111-d603-4dc7-a076-1d6255393951)

10.	In the Available in Target Database column, view the number of audit records for the UNIFIED_AUDIT_TRAIL.
o	In our case, the number of records in the UNIFIED_AUDIT_TRAIL is small because your target database has just been provisioned. For an older target database, however, there are probably a large number of audit records.
o	Oracle Data Safe splits up the numbers by month. These values help you to decide on a start date for the Oracle Data Safe audit trail.
o	Don't worry if the number of audit records on your system is different than what is shown below.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/fe160fcf-8e51-4115-8760-721b4b2072db)

Task 6: Start audit data collection
1.	In the breadcrumb at the top of the page, click Activity Auditing.
2.	On the left under Related Resources, click Audit Trails.
3.	From the Compartment drop-down list on the left, make sure your compartment is selected.
4.	From the Target Databases drop-down list on the left, select your target database.
5.	On the right, click the name of your target database for the UNIFIED_AUDIT_TRAIL.
The Audit Trail Details page is displayed.
6.	Click Start.
A Start Audit Trail: UNIFIED_AUDIT_TRAIL dialog box is displayed.
7.	Configure a start date based on the data in the Compute Audit Volume region of the audit profile that you viewed in task 5 (step 10). For example, if you have one month listed (Feb 2023), you can set the start date to the beginning of January.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/5ec3a024-5c1e-4888-ac11-ffe76d6a0173)

8.	Click Start. Wait for the Collection State to change from STARTING to COLLECTING and then to IDLE. It takes about one minute.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/5cbe7b0e-5e58-4f80-8c08-eebe1e0aadcd)

Task 7: Review the Activity Auditing dashboard
1.	In the breadcrumb at the top of the page, click Activity Auditing.
By default, the Activity Auditing dashboard shows you a summary of audit events for the last one week for all target databases in the form of charts and tables. On the left under List Scope and Filters, you can filter by compartment, time period, and target database.
2.	From the Compartments drop-down list on the left, make sure your compartment is selected.
3.	From the Target Databases drop-down list on the left, select your target database. The dashboard is automatically updated to include audit event statistics for only your target database.
4.	Review the charts.
o	The Failed Login Activity chart shows you the number of failed logins on your target database for the last one week. You may or may not have any failed logins, depending on how you have interacted in Database Actions so far.
o	The Admin Activity chart shows you the number of database schema changes, logins, audit setting changes, and entitlement changes on your target database for the last one week.
o	The All Activity chart shows you the total count of audit events on your target database for the specified time period.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/560d723c-d069-4dbf-9dc9-a6bb9249e6e4)

5.	On the Events Summary tab, review the statistics for audit event categories.
Statistics include the number of target databases that have an audit event in each event category and the total number of events per category. Because you are viewing statistics for your target database only, the Target Databases column shows ones.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/6b561cf5-ea54-41cf-83cf-2467b58d0d3a)


6.	Click the Target Summary tab and review the various audit event counts per target database.
Audit events include the number of login failures, schema changes, entitlement changes, audit settings changes, all activity (all audit events), Database Vault violations, and Database Vault policy changes.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/5c4192ea-a667-4932-9088-ae3b43a2b9c3)


Task 8: Provision audit policies
1.	Under Related Resources, click Audit Policies.
2.	From the Compartment drop-down list on the left, make sure your compartment is selected.
3.	From the Target Databases drop-down list on the left, select your target database.
4.	On the right, click the name of your target database.
5.	Notice that the following custom audit policies are provisioned on your target database, but not yet enabled:
o	APP_USER_NOT_APP_SERVER
o	ADB_OPERATOR_AUDIT
o	EMPSEARCH_SELECT_USAGE_BY_PETE
o	EMP_RECORD_CHANGES
6.	Click Update and Provision.
The Provision Audit Policies panel is displayed.
7.	Select Exclude Data Safe user activity.
8.	Under Basic Auditing, select Database Schema Changes and Critical Database Activity.
9.	Under Admin Activity Auditing, select Admin User Activity.
10.	Under Custom Policies, select APP_USER_NOT_APP_SERVER.
11.	Click Update and Provision to provision the selected policies on your target database.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/562a7728-2502-412b-b120-c193c444de6a)

12.	Wait for the provisioning to finish, and then view the updated policy information on the page. Notice that the policies you enabled now have green circles.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/089453cc-4537-45ee-a713-10ba79a48324)


Task 9: Analyze the audit events for your target database
1.	In the breadcrumb at the top of the page, click Activity Auditing.
2.	From the Target Databases drop-down list on the left, select your target database.

The dashboard is automatically updated to include audit event statistics for your target database. Do you notice any difference in the numbers?The dashboard is automatically updated to include audit event statistics for your target database. Do you notice any difference in the numbers?

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/7b4144b9-0350-4671-9e70-1a117033055b)

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/73c44921-ae4e-4354-9d44-b8742ca0419e)

3.	You notice that there are schema changes. To investigate, on the Events Summary tab, click Schema Changes By Admin to view more detail.
4.	On the Schema Changes By Admin page, review the following:
o	The filters set at the top of the page. There are two filters set on Operation Time, setting the time period for the past one week. There is one filter set on Target Id, setting the target database to your database.
o	The total number of targets, database users, client hosts, CREATE statements, ALTER statements, and DROP statements
o	The total number of events
o	The individual audit events

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/2934ad7f-95f6-4f15-97ec-23b7410ebd04)

5.	Click the down arrow at the end of any row in the event table to view more detail about the event. When you click the down arrow, it changes to an up arrow.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/0fa9a4b3-db2d-489b-a32b-eaa1526df80e)

6.	What was the SQL issued?

Answer: Scroll down to the SQL Text line item. Here you can choose to show the SQL or copy it. The SQL issued was as follows:

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/587ed248-fff1-42b0-b78e-dff82ef14ffa)

Task 10: View the All Activity report
By default, the All Activity report shows audit events for the past one week for all target databases in the selected compartment(s).

1.	Under Related Resources, click Audit Reports. Oracle Data Safe has the following predefined audit reports:
o	All Activity
o	Admin Activity
o	User/Entitlement Changes
o	Audit Policy Changes
o	Login Activity
o	Data Access
o	Data Modification
o	Database Schema Changes
o	Data Safe Activity
o	Database Vault Activity

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e2c128f6-6254-498e-9a13-bd544f439834)

2.	Make sure that your compartment is selected. Deselect Include child compartments.
3.	Click the All Activity report to view it.
4.	View the filters set in the report.
o	By default, the report is filtered to show audit events for the past one week for all target databases in the selected compartment(s).
o	You can create additional filters as needed.

5.	View the totals in the report.
o	You can click Targets, DB Users, and Client Hosts to view the list of targets, database users, and client hosts respectively.
o	If you click DMLs, Privilege Changes, DDLs, User/Entitlement Changes, Login Failures, Login Successes, or Total Events, the audit events table is filtered accordingly.
6.	Scroll down and view the individual audit events.
7.	To view more detail for a particular audit event, click the down arrow to expand the row and show details for the particular event. For some details, you can copy their values to the clipboard.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/c56a3b67-2c49-4b07-8368-88af080b3e34)

Task 11: Create a custom audit report
1.	At the top of the All Activity report, add the following two filters. To add a filter, click + Another Filter. When you are done setting the filter parameters, click Apply.
o	Target = your-target-database-name
o	Object Owner = HCM1
2.	Click Manage Columns. In the Manage Columns panel, select Target, DB User, Event, Object, Operation Time, and Unified Audit Policies columns. Click Apply Changes.
The table displays the selected columns. Also notice that the totals are adjusted too.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e3f0e3ea-1cdd-4499-aa95-46dcc2fb3ec6)

3.	Click Create Custom Report.
The Create Custom Report dialog box is displayed.
4.	Enter the display name All Activity Report on schema: HCM1 in the target your-target-database-name. Enter an optional description. Select your compartment, if needed. Click Create Custom Report and wait for the report to generate.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e93437f9-2aaf-44c0-b2cd-1b882dc030b3)

5.	In the Create Custom Report dialog box, click the click here link to navigate to your custom report.
o	If you need to modify your custom report, you can click Save Report to save the changes.
o	To view your custom report in the future, under Related Resources for Activity Auditing, click Audit Reports. Click the Custom Reports tab, and then click the name of your custom audit report.

Task 12: Generate and download a custom audit report as a PDF
1.	On the custom audit report page, click Generate Report.
The Generate Report dialog box is displayed.
2.	Leave PDF selected.
3.	Enter the display name All Activity Report on schema: HCM1 in the target your-target-database-name.
4.	(Optional) Enter a description.
5.	Make sure your compartment is selected.
6.	Leave the report start time as is.
7.	Click Generate Report and wait until the PDF report is generated. A message is displayed stating that report generation is complete.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/735b23f2-884b-4363-98e7-b7f699f35a95)


8.	Click the here link to download the report.
 9.	If you are prompted to open or save the report, choose to save.
10.	Close the Generate Report dialog box.
11.	Open the PDF report and view it.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e0229734-1129-47ed-9977-31afa0323f08)

Task 13: Finish the Race (Send Email with the Report)
Race Officer: [marcel.lamarca@oracle.com)
Subject: {EMPRESA} Autonomous Race
Attached File or Files : 
DFReport.pdf (Reporte Generado por DataSafe)
DManagement.pdf (Pantalla Evidencia de Habilitación de Datamanagement)

DMCapacityManagement.pdf (Pantalla Evidencia Con el Dashboard de Capacity Management)

You are Ready………………!!!!!!!!!!!!!









