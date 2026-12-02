# 📖 Chapter 5 - Creating New User Accounts

### Why User Accounts Matter

One of the most common responsibilities of a help desk technician or system administrator is creating user accounts.

When a new employee joins a company, they need a way to sign in to their computer, access company resources, and use applications required for their job. Active Directory allows administrators to create and manage these accounts from a central location.

At Palmetto Technology Solutions, employee accounts are managed through Active Directory Users and Computers (ADUC).

### Before Creating a User Account

Before creating an account, it is important to know where the account should be stored.

In Chapter 4, Organizational Units were created to help keep Active Directory organized. For this guide, employee accounts will be stored inside the **Employees** Organizational Unit.

Placing accounts in a logical location from the beginning makes them easier to find and manage later.

### Using a Naming Convention

Most organizations use a naming convention when creating user accounts.

A naming convention helps keep account names consistent and makes it easier for administrators to identify users.

For this guide, the username will be created using the employee's first initial followed by their last name.

Examples:

| **Employee Name** | **Username** |
| ----------------- | ------------ |
| Brad Cassidy      | bcassidy     |
| Sara Evans        | sevans       |
| Austin Ivester    | aivester     |
| Kayleigh Haber    | khaber       |

Using a consistent naming convention helps prevent confusion and keeps Active Directory organized.

### Creating a New User

To create a new employee account:

{% stepper %}
{% step %}
#### Open ADUC

Open Active Directory Users and Computers (ADUC).
{% endstep %}

{% step %}
#### Select the Employees Organizational Unit

Select the Employees Organizational Unit.
{% endstep %}

{% step %}
#### Create a user

Right-click the Organizational Unit.

Select **New** > **User**.
{% endstep %}
{% endstepper %}

### Figure 5.1 – New User Information

![Figure 5.1 – New User Information](../.gitbook/assets/68_New_User_Information.png)

Enter the employee's first name, last name, and full name.

Once the information has been entered, select **Next**.

### Creating the Username

The next screen asks for the user's logon name.

This is the username the employee will use when signing in to the domain.

### Figure 5.2 – User Logon Name

![Figure 5.2 – User Logon Name](../.gitbook/assets/69_User_Logon_Name.png)

For this example, the username is:

bcassidy

Choosing clear and consistent usernames helps administrators identify accounts and reduces confusion during troubleshooting.

### Setting the Initial Password

The next step is assigning a temporary password.

### Figure 5.3 – Password Configuration

![Figure 5.3 – Password Configuration](../.gitbook/assets/70_User_Password_Configuration.png)

When creating a new account, administrators often require the user to change their password at first logon.

This is considered a best practice because the administrator knows the temporary password. Requiring the user to change it ensures that only the employee knows their final password.

For this reason, the following option should remain selected:

> User must change password at next logon

### Verifying the Account

After the wizard is completed, the new account should appear in the Employees Organizational Unit.

### Figure 5.4 – User Successfully Created

![Figure 5.4 – User Successfully Created](../.gitbook/assets/71_Brad_Cassidy_User_Created.png)

If the account appears in ADUC, the user has been successfully created.

### Additional Employee Accounts

To simulate a real business environment, several employee accounts were created for Palmetto Technology Solutions.

These accounts will be used throughout the remainder of this guide when demonstrating password resets, group membership, and account management tasks.

The employee accounts include:

* Brad Cassidy
* Sara Evans
* Austin Ivester
* Kayleigh Haber

### Figure 5.5 – Employee Accounts

![Figure 5.5 – Employee Accounts](../.gitbook/assets/72_All_Users_Created.png)

{% hint style="info" %}
**Why This Matters**

Every Active Directory environment starts with user accounts.

Without user accounts, employees cannot sign in, access company resources, or receive permissions through security groups.

Creating accounts correctly from the beginning helps maintain a secure and organized environment.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned how to create user accounts in Active Directory, apply a naming convention, configure temporary passwords, and verify that accounts were successfully created.

In the next chapter, you'll learn how to reset user passwords and handle one of the most common support requests received by help desk technicians.
{% endhint %}
