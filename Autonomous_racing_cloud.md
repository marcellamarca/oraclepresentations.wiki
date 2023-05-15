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
Database Actions provides a way for you to run SQL commands on your target database. The step-by-step instructions for accessing Database Actions are covered here. The labs simply say to "access the SQL worksheet 







