---
hidden: true
coverY: 0
---

# GITBook Draft

## Chapter 1: Lab Overview & Environment

### Welcome

Before creating users, resetting passwords, and managing groups, it helps to understand the environment you'll be working in.

For this project, I created a Windows Server 2022 Active Directory environment for a fictional mid-sized company. The environment will be used throughout this guide to demonstrate the user and access management tasks that help desk technicians and junior administrators perform every day.

### What Is Active Directory?

Active Directory is Microsoft's directory service that helps organizations manage users, computers, passwords, groups, and access to resources from one central location.

Think of Active Directory as a digital employee directory. Instead of storing information on individual computers, everything is managed from a central server called a Domain Controller.

If a user forgets a password, needs access to a shared folder, or joins a new department, an administrator can manage those changes through Active Directory.

### Lab Environment

The environment used in this guide includes:

* Windows Server 2022
* Active Directory Domain Services (AD DS)
* Domain Name System (DNS)
* A Domain Controller named DC01
* A domain named adlab.local

Several Organizational Units (OUs), user accounts, and security groups were created to simulate a real business environment.

### The Domain Controller

The Domain Controller for this environment is named DC01.

A Domain Controller is a server that stores information about users, groups, computers, and security settings. When users sign in, change passwords, or access company resources, the Domain Controller helps verify that they have permission to do so.

Throughout this guide, DC01 will be used to manage all Active Directory objects.

### Screenshot 106 – Active Directory Lab Complete

Insert Screenshot: 106\_Active\_Directory\_Lab\_Complete.png

The Local Server page confirms that Active Directory Domain Services and DNS are installed and operating correctly on DC01.

### Chapter Summary

In this chapter, you were introduced to the Active Directory environment used throughout the guide. In the next chapter, you'll learn the core Active Directory concepts that every new IT professional should understand before managing users and permissions.

## Chapter 2: Introduction to Active Directory

### What Is Active Directory?

Before creating users, resetting passwords, and managing groups, it helps to understand what Active Directory actually is and why companies use it.

Think of Active Directory as a digital employee directory. Instead of creating separate accounts on every computer, Active Directory stores user accounts, passwords, groups, and permissions in one central location.

For example, if an employee forgets a password, changes departments, or needs access to a shared folder, an administrator can manage those changes through Active Directory rather than logging into multiple computers. This makes managing users much easier, especially as a company grows.

Throughout this guide, Active Directory will be used to manage employee accounts for a fictional company called **Palmetto Technology Solutions**.

### Key Terms You Should Know

Before using Active Directory Users and Computers (ADUC), there are a few terms you'll see throughout this guide.

#### Domain Controller (DC)

A Domain Controller is the server that runs Active Directory.

Think of it as the central hub of the network. When a user signs in, changes a password, or accesses a company resource, the Domain Controller helps verify that the user has the correct permissions.

In this guide, the Domain Controller is:

DC01

#### Organizational Unit (OU)

An Organizational Unit, usually called an OU, is used to organize users and resources within Active Directory.

A simple way to think about OUs is as folders that help keep users organized. Instead of putting every user in one big list, administrators can separate employees by department.

The OUs used in this guide are:

* Employees
* IT
* HR
* Sales

#### Security Group

Security Groups are used to simplify permission management.

Instead of assigning permissions to individual users one at a time, administrators can place users into a group and assign permissions to the group.

For example:

IT\_Users

HR\_Users

Sales\_Users

If a new employee joins the IT department, the administrator only needs to add the user to the IT\_Users group.

#### Group Policy

Group Policy allows administrators to apply settings and rules across an organization.

Examples include:

* Password requirements
* Security settings
* Desktop restrictions
* Software configurations

While Group Policy is not the primary focus of this guide, it works alongside Active Directory and plays an important role in system administration.

### Active Directory at Palmetto Technology Solutions

For this guide, we will use a fictional company called **Palmetto Technology Solutions**.

The company has four departments:

* Employees
* IT
* HR
* Sales

Active Directory allows the company to organize users, manage passwords, control permissions, and keep employee accounts organized.

### Figure 2.1 – Organizational Structure

```
Palmetto Technology Solutions
│
├── Employees
│   ├── Brad Cassidy
│   ├── Sara Evans
│   ├── Austin Ivester
│   └── Kayleigh Haber
│
├── IT
│   └── IT_Users
│
├── HR
│   └── HR_Users
│
└── Sales
    └── Sales_Users
```

**Figure 2.1:** Organizational structure used throughout the Active Directory environment for Palmetto Technology Solutions.

### Why This Matters

As an IT technician or help desk professional, many of the tasks you perform will involve Active Directory.

Common tasks include:

* Creating new user accounts
* Resetting passwords
* Unlocking accounts
* Managing security groups
* Updating user information
* Assigning permissions

Understanding these basic concepts now will make the hands-on tasks in the remaining chapters much easier to follow.

### Chapter Summary

In this chapter, you learned the basic concepts behind Active Directory and how Palmetto Technology Solutions uses it to manage employees and resources.

In the next chapter, you'll open Active Directory Users and Computers (ADUC) and learn how to navigate the tool used to manage users, groups, and Organizational Units.

## Chapter 3: Navigating Active Directory Users and Computers (ADUC)

### What Is ADUC?

Now that you understand the basic concepts behind Active Directory, it's time to start working with the tool you'll use throughout the rest of this guide.

Active Directory Users and Computers, commonly called **ADUC**, is one of the primary tools used to manage users, groups, computers, and Organizational Units within an Active Directory environment.

Think of ADUC as the control panel for Active Directory. If a user needs a password reset, a new employee account needs to be created, or a user needs to be added to a security group, ADUC is usually where those changes happen.

As a help desk technician or junior system administrator, this is one of the tools you'll likely use the most.

### Opening ADUC

To open Active Directory Users and Computers:

{% stepper %}
{% step %}
#### Open Server Manager

Open **Server Manager**.
{% endstep %}

{% step %}
#### Select Tools

Select **Tools** from the top menu.
{% endstep %}

{% step %}
#### Open Active Directory Users and Computers

Click **Active Directory Users and Computers**.

Once the console opens, you'll see the Active Directory structure for the domain.
{% endstep %}
{% endstepper %}

### Figure 3.1 – Active Directory Users and Computers

Insert Screenshot:

60\_ADUC\_Open.png

### Understanding the ADUC Interface

When ADUC opens for the first time, it can look a little overwhelming. The good news is that you'll mainly be working with just two sections.

#### The Left Pane

The left side displays the Active Directory hierarchy.

This area contains:

* The domain
* Organizational Units (OUs)
* Default containers
* Other Active Directory objects

For this guide, the domain is:

adlab.local

As you expand folders, you'll see the structure used by Palmetto Technology Solutions.

#### The Right Pane

The right side displays the contents of whatever is selected on the left.

For example:

* Clicking an OU displays the users and groups inside it.
* Clicking a group displays information about that group.
* Clicking a container displays the objects stored within it.

Think of the left pane as the folder structure and the right pane as the contents of the selected folder.

### Default Containers vs. Organizational Units

One thing that often confuses beginners is the difference between default containers and Organizational Units.

When Active Directory is installed, it automatically creates several containers such as:

* Builtin
* Computers
* Domain Controllers
* Users

These are created by Windows and serve specific purposes within Active Directory.

Organizational Units, on the other hand, are created by administrators to help organize the environment.

For Palmetto Technology Solutions, the following OUs were created:

* Employees
* IT
* HR
* Sales

Instead of placing every user into a single location, OUs allow administrators to organize accounts in a way that makes sense for the business.

### Using the Search Feature

As organizations grow, finding specific users can become difficult.

Rather than manually browsing through multiple Organizational Units, ADUC includes a search feature that allows administrators to quickly locate users, groups, and computers.

This feature is especially useful when troubleshooting account issues or locating users in larger environments.

### Why Learning ADUC Is Important

Most daily Active Directory tasks begin in ADUC.

Some common examples include:

* Creating new user accounts
* Resetting passwords
* Unlocking user accounts
* Creating security groups
* Adding users to groups
* Disabling and enabling accounts

Learning how to navigate ADUC now will make all of these tasks much easier in the chapters ahead.

### Chapter Summary

In this chapter, you learned how to open Active Directory Users and Computers and navigate the interface. You also learned the difference between default containers and Organizational Units and got a better understanding of how Active Directory objects are organized.

In the next chapter, you'll take a closer look at Organizational Units and learn how they help keep Active Directory organized.

## Chapter 4: Understanding Organizational Units (OUs)

### What Is an Organizational Unit?

Now that you've learned how to navigate Active Directory Users and Computers (ADUC), the next step is understanding Organizational Units, commonly called OUs.

An Organizational Unit is used to organize users, groups, computers, and other Active Directory objects.

The easiest way to think about an OU is as a folder.

Just like folders help organize files on your computer, OUs help organize objects inside Active Directory. Instead of putting everything into one large list, administrators can separate resources into logical sections that are easier to manage.

For example, a company might create separate OUs for Human Resources, Sales, and Information Technology. This makes it easier to find users and manage access based on department.

### Why Not Just Use the Default Users Container?

This is one of the first questions many beginners ask.

When Active Directory is installed, a default container called **Users** is automatically created. While it is possible to store user accounts there, most organizations avoid using it for everyday user management.

Imagine a company with hundreds or even thousands of employees. Storing every account in one location would quickly become difficult to manage.

Using Organizational Units creates a cleaner structure and makes it easier to find users when performing administrative tasks such as password resets, account unlocks, and group management.

### Organizational Units at Palmetto Technology Solutions

For this guide, Palmetto Technology Solutions uses four Organizational Units:

* Employees
* IT
* HR
* Sales

This structure organizes Active Directory based on department and helps keep employee accounts separated in a logical way.

### Figure 4.1 – Organizational Unit Structure

Insert Screenshot:

65\_Organizational\_Units\_Completed.png

The Organizational Units shown above will be used throughout the remainder of this guide.

### What Can Be Stored Inside an OU?

Another common beginner question is:

> What actually goes inside an OU?

Organizational Units can contain:

* User accounts
* Security groups
* Computer accounts
* Other Active Directory objects

In this guide, the Employees OU will contain user accounts, while the IT, HR, and Sales OUs help represent the company's departmental structure.

As the environment grows, Organizational Units help keep those objects organized and easy to find.

### How OUs Help Administrators

Organizational Units do much more than make Active Directory look organized.

They help administrators:

* Quickly locate users
* Separate departments
* Simplify account management
* Manage resources more efficiently
* Support future growth

Even in small environments, creating a logical OU structure helps reduce confusion and keep Active Directory organized.

### A Real-World Example

Imagine a new employee joins the HR department.

Without Organizational Units, an administrator might have to search through a large list of users to find the correct account location.

With Organizational Units, the administrator can simply open the HR OU and immediately work within that department's area of Active Directory.

As organizations grow, this saves time and makes administration much easier.

### Why This Matters

The next chapter focuses on creating user accounts.

Before creating users, it is important to have a place to store and organize those accounts. Organizational Units provide that structure.

Creating a well-organized environment now makes future administrative tasks much easier.

### Chapter Summary

In this chapter, you learned what Organizational Units are, why they are important, and how Palmetto Technology Solutions uses them to organize users and resources.

You also learned why administrators typically use Organizational Units instead of storing every account in the default Users container.

In the next chapter, you'll begin creating user accounts within Active Directory and adding employees to the environment.

## Chapter 5: Creating New User Accounts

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

Insert Screenshot:

68\_New\_User\_Information.png

Enter the employee's first name, last name, and full name.

Once the information has been entered, select **Next**.

### Creating the Username

The next screen asks for the user's logon name.

This is the username the employee will use when signing in to the domain.

### Figure 5.2 – User Logon Name

Insert Screenshot:

69\_User\_Logon\_Name.png

For this example, the username is:

bcassidy

Choosing clear and consistent usernames helps administrators identify accounts and reduces confusion during troubleshooting.

### Setting the Initial Password

The next step is assigning a temporary password.

### Figure 5.3 – Password Configuration

Insert Screenshot:

70\_User\_Password\_Configuration.png

When creating a new account, administrators often require the user to change their password at first logon.

This is considered a best practice because the administrator knows the temporary password. Requiring the user to change it ensures that only the employee knows their final password.

For this reason, the following option should remain selected:

> User must change password at next logon

### Verifying the Account

After the wizard is completed, the new account should appear in the Employees Organizational Unit.

### Figure 5.4 – User Successfully Created

Insert Screenshot:

71\_Brad\_Cassidy\_User\_Created.png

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

Insert Screenshot:

72\_All\_Users\_Created.png

### Why This Matters

Every Active Directory environment starts with user accounts.

Without user accounts, employees cannot sign in, access company resources, or receive permissions through security groups.

Creating accounts correctly from the beginning helps maintain a secure and organized environment.

### Chapter Summary

In this chapter, you learned how to create user accounts in Active Directory, apply a naming convention, configure temporary passwords, and verify that accounts were successfully created.

In the next chapter, you'll learn how to reset user passwords and handle one of the most common support requests received by help desk technicians.

## Chapter 6: Resetting User Passwords

### One of the Most Common Help Desk Tasks

If you work in IT long enough, someone is eventually going to forget a password.

Maybe they recently returned from vacation. Maybe they have not logged in for a while. Maybe they simply cannot remember the password they set last month.

Whatever the reason, password reset requests are among the most common support tickets handled by help desk technicians and system administrators.

Fortunately, Active Directory provides a quick and secure way to reset passwords and help users regain access to their accounts.

### When Should a Password Be Reset?

A password reset is typically performed when:

* A user forgets a password
* A new employee account is created
* A password may have been compromised
* A user is unable to sign in because of password-related issues

{% hint style="warning" %}
Before resetting a password, administrators should always verify the user's identity according to company policy.

This helps prevent unauthorized individuals from gaining access to company accounts.
{% endhint %}

### Locating the User Account

To begin the password reset process:

{% stepper %}
{% step %}
#### Open ADUC

Open **Active Directory Users and Computers (ADUC)**.
{% endstep %}

{% step %}
#### Navigate to the correct Organizational Unit

Navigate to the Organizational Unit containing the user account.
{% endstep %}

{% step %}
#### Locate the user account

Locate the user account that requires a password reset.
{% endstep %}

{% step %}
#### Open the administration menu

Right-click the account.
{% endstep %}
{% endstepper %}

### Figure 6.1 – User Administration Menu

Insert Screenshot:

90\_User\_Administration\_Menu.png

The administration menu contains several account management options, including the ability to reset a user's password.

### Resetting the Password

After opening the administration menu:

{% stepper %}
{% step %}
#### Select Reset Password

Select **Reset Password**.
{% endstep %}

{% step %}
#### Enter a temporary password

Enter a temporary password.
{% endstep %}

{% step %}
#### Confirm the temporary password

Confirm the temporary password.
{% endstep %}

{% step %}
#### Review the available password options

Review the available password options.
{% endstep %}

{% step %}
#### Apply the change

Select **OK**.
{% endstep %}
{% endstepper %}

### Figure 6.2 – Reset Password Dialog Box

Insert Screenshot:

91\_Reset\_Password\_Window.png

### Figure 6.3 – Password Reset Configuration

Insert Screenshot:

92\_Reset\_Password\_Configuration.png

Once the password has been entered, Active Directory will update the account with the new temporary password.

### Why Require a Password Change?

One setting that should usually remain enabled is:

> User must change password at next logon

A beginner may wonder why this setting is important.

The answer is simple.

If an administrator creates the password, the administrator knows the password.

Requiring the user to choose a new password during sign-in ensures that only the user knows the final password. This improves security and follows common administrative best practices.

### Verifying the Password Reset

After selecting **OK**, Active Directory will display a confirmation message indicating that the password reset was successful.

### Figure 6.4 – Password Reset Successful

Insert Screenshot:

93\_Password\_Reset\_Success.png

A successful confirmation message indicates that the new password has been applied to the account.

### What Happens Next?

After the password has been reset, the user will sign in using the temporary password provided by the administrator.

If the **User must change password at next logon** option was selected, the user will immediately be prompted to create a new password before gaining access to company resources.

Once the password has been changed, the temporary password will no longer work.

### A Common Beginner Mistake

One common mistake is assuming the job is finished as soon as the password is reset.

The user still needs the temporary password in order to sign in.

Administrators should securely provide the temporary password to the user and explain that they will be required to change it during the next sign-in.

Taking a moment to explain the process can prevent confusion and reduce follow-up support requests.

### Why This Matters

Password resets are one of the most common Active Directory tasks.

Being able to quickly locate an account, reset a password, and explain the next steps helps users get back to work faster and reduces downtime.

For many new IT professionals, password resets are often one of the first Active Directory responsibilities they handle independently.

### Chapter Summary

In this chapter, you learned how to reset user passwords in Active Directory, assign temporary passwords, and require users to change their password at the next logon.

You also learned what happens after a password reset and how to avoid common mistakes when assisting users.

In the next chapter, you'll learn how to unlock user accounts and resolve another common issue frequently encountered by help desk technicians.

## Chapter 7: Unlocking User Accounts

### Why Accounts Become Locked

Most account lockouts happen for a simple reason: too many failed sign-in attempts.

Maybe a user forgot their password and entered the wrong one several times. Maybe they recently changed their password and accidentally continued using the old one. Whatever the reason, Active Directory may temporarily lock the account to help protect it from unauthorized access.

While account lockouts can be frustrating for users, they are an important security feature designed to help protect company resources.

### Password Reset vs. Account Unlock

One of the most common beginner mistakes is assuming that password resets and account unlocks are the same thing.

They are not.

A password reset changes the user's password.

An account unlock removes the lockout status and allows the user to try signing in again.

Sometimes a password reset is needed.

Sometimes an account unlock is needed.

Sometimes both actions are required.

Before making changes, it is important to identify the actual problem.

### How Do You Know an Account Is Locked?

Users will often contact the help desk and say something like:

> "I know my password is correct, but I still can't sign in."

This is usually a good sign that the account may be locked.

Common indicators include:

* The user recently entered an incorrect password multiple times.
* The user receives a message stating the account is locked.
* The password was recently changed and the old password is still being used.
* The user continues experiencing sign-in issues even after using the correct password.

When these situations occur, the account should be checked before resetting the password.

### Locating the User Account

To determine whether an account is locked:

{% stepper %}
{% step %}
#### Open ADUC

Open **Active Directory Users and Computers (ADUC)**.
{% endstep %}

{% step %}
#### Navigate to the correct Organizational Unit

Navigate to the Organizational Unit containing the user account.
{% endstep %}

{% step %}
#### Locate the user account

Locate the user account.
{% endstep %}

{% step %}
#### Open account properties

Right-click the account.

Select **Properties**.
{% endstep %}
{% endstepper %}

The account settings can then be reviewed from the user's properties window.

### Unlocking the Account

If the account has been locked, Active Directory provides an option to unlock it.

### Figure 7.1 – Account Properties

Insert Screenshot:

94\_User\_Properties\_Account\_Tab.png

Within the **Account** tab, an unlock option becomes available when the account is locked.

### Figure 7.2 – Unlock Account Option

Insert Screenshot:

96\_Unlock\_Account\_Option.png

To unlock the account:

{% stepper %}
{% step %}
#### Select Unlock Account

Select the **Unlock Account** option.
{% endstep %}

{% step %}
#### Apply the change

Select **Apply**.
{% endstep %}

{% step %}
#### Close the properties window

Select **OK**.
{% endstep %}
{% endstepper %}

Once these changes are applied, the account is unlocked and the user can attempt to sign in again.

### What Happens After the Account Is Unlocked?

Another common beginner question is:

> "Does unlocking the account automatically change the password?"

The answer is no.

Unlocking an account simply removes the lockout status.

The user will continue using the same password unless a password reset is performed separately.

If the user still does not know the password, you may need to complete a password reset in addition to unlocking the account.

### A Common Beginner Mistake

One common mistake is immediately resetting the password without checking if the account is locked.

While resetting the password may solve some sign-in problems, it does not automatically identify the actual cause of the issue.

Before making changes, take a moment to determine whether the problem is:

* A locked account
* A forgotten password
* A disabled account
* Another sign-in issue

Understanding the problem first often saves time and prevents unnecessary changes.

### Why This Matters

Account lockouts are a normal part of Active Directory administration.

Knowing how to identify and unlock locked accounts helps users get back to work quickly and reduces unnecessary downtime.

For many help desk technicians, account unlock requests are among the most common support tickets they handle.

### Chapter Summary

In this chapter, you learned why Active Directory accounts become locked, how to identify a locked account, and how to safely unlock it.

You also learned the difference between unlocking an account and resetting a password, which is an important distinction for anyone supporting users in an Active Directory environment.

In the next chapter, you'll learn how to create and manage security groups, making it easier to manage permissions across multiple users.

## Chapter 8: Creating and Managing Security Groups

### Why Security Groups Matter

Imagine that Palmetto Technology Solutions hires five new employees for the IT department.

You could give each employee access to shared folders, printers, and other resources one at a time. While that approach works, it quickly becomes difficult to manage as the company grows.

This is where security groups become useful.

A security group allows administrators to manage permissions for multiple users at the same time. Instead of assigning permissions to each user individually, permissions can be assigned to a group. Users then receive access by becoming members of that group.

This saves time, reduces administrative work, and helps keep access management organized.

### What Is a Security Group?

A security group is a collection of user accounts that share similar access requirements.

For example, employees in the IT department may need access to the same resources. Rather than assigning permissions to each employee individually, administrators can create a security group and assign permissions to that group.

Any user added to the group automatically receives the same access.

Think of a security group like a team roster. When a new player joins the team, they automatically become part of the group and receive the same benefits as the other members.

### Security Groups at Palmetto Technology Solutions

For this guide, the following security groups were created:

* IT\_Users
* HR\_Users
* Sales\_Users

These groups help organize employees by department and provide a simple way to manage permissions.

As the company grows, additional users can be added to the appropriate group without having to reconfigure permissions for each individual account.

### Creating a Security Group

To create a new security group:

{% stepper %}
{% step %}
#### Open ADUC

Open **Active Directory Users and Computers (ADUC)**.
{% endstep %}

{% step %}
#### Navigate to the appropriate Organizational Unit

Navigate to the appropriate Organizational Unit.
{% endstep %}

{% step %}
#### Create a group

Right-click the Organizational Unit.

Select **New** > **Group**.
{% endstep %}
{% endstepper %}

### Figure 8.1 – New Group Window

Insert Screenshot:

85\_IT\_Users\_Group\_Configuration.png

The New Group window allows administrators to create and configure a security group.

### Understanding Group Scope and Group Type

When creating a new group, Active Directory asks for two settings:

#### Group Scope

For most beginner Active Directory environments, **Global** is the appropriate choice.

Global groups are commonly used to organize users within the same domain and are the most common option used for departmental groups.

#### Group Type

For this guide, the group type should be:

Security

Security groups are used to assign permissions and provide access to resources.

A beginner does not need to memorize every available option. Just remember that most user-access groups in this guide are created as **Global Security Groups**.

### Verifying the Group Was Created

After creating the group, it should appear in the selected Organizational Unit.

### Figure 8.2 – Security Groups Created

Insert Screenshot:

86\_All\_Security\_Groups\_Created.png

If the new group appears within Active Directory Users and Computers, the group has been successfully created.

### Why Companies Use Security Groups

A common beginner question is:

> Why not just give permissions directly to users?

While that approach may work in a small environment, it becomes difficult to manage as the organization grows.

Imagine hiring ten new Sales employees.

Without security groups, permissions would need to be assigned to each employee individually.

With security groups, an administrator only needs to add the employees to the Sales\_Users group.

The permissions have already been assigned to the group, so access management becomes much easier.

### A Common Beginner Mistake

One mistake beginners often make is assigning permissions directly to individual users whenever possible.

While this works, it quickly becomes difficult to track and manage.

A better approach is:

1. Assign permissions to groups.
2. Add users to groups.

This method is easier to manage, easier to troubleshoot, and follows common Active Directory best practices.

### Why This Matters

Security groups are one of the most important tools in Active Directory.

They help administrators manage permissions efficiently, maintain consistency, and reduce administrative overhead.

Understanding how security groups work is an important step toward managing user access in a professional environment.

### Chapter Summary

In this chapter, you learned what security groups are, why organizations use them, and how to create and verify a new security group in Active Directory.

In the next chapter, you'll learn how to add users to security groups and use group membership to manage access more effectively.

## Chapter 9: Adding Users to Security Groups

### Putting Everything Together

So far in this guide, you have learned how to:

* Create user accounts
* Reset passwords
* Unlock user accounts
* Create security groups

Now it's time to connect those pieces together.

Creating a security group is important, but the group does not do much until users are added to it. Once users become members of a security group, they can receive the permissions and access that have been assigned to that group.

This is one of the most common tasks performed by help desk technicians and system administrators.

### Why Add Users to Groups?

Imagine that a new employee joins the IT department at Palmetto Technology Solutions.

Without security groups, an administrator would need to manually assign permissions to that employee.

With security groups, the process is much simpler:

{% stepper %}
{% step %}
#### Create the security group

Create the security group.
{% endstep %}

{% step %}
#### Assign permissions to the group

Assign permissions to the group.
{% endstep %}

{% step %}
#### Add users to the group

Add users to the group.
{% endstep %}
{% endstepper %}

Any user added to that group automatically receives the same access as the other members.

This makes user management much easier and helps maintain consistency across the organization.

### Group Membership at Palmetto Technology Solutions

For this guide, the following security groups were created:

* IT\_Users
* HR\_Users
* Sales\_Users

Employees are assigned to groups based on their department.

| **Employee**   | **Security Group** |
| -------------- | ------------------ |
| Brad Cassidy   | IT\_Users          |
| Sara Evans     | HR\_Users          |
| Austin Ivestor | Sales\_Users       |
| Kayleigh Haber | Sales\_Users       |

This structure keeps permissions organized and helps ensure that employees receive the appropriate access for their role.

### Method One: Using the Group's Members Tab

One way to add a user to a security group is through the group's properties.

To add a user:

{% stepper %}
{% step %}
#### Open ADUC

Open **Active Directory Users and Computers (ADUC)**.
{% endstep %}

{% step %}
#### Locate the security group

Locate the security group.
{% endstep %}

{% step %}
#### Open group properties

Right-click the group and select **Properties**.
{% endstep %}

{% step %}
#### Select Members

Select the **Members** tab.
{% endstep %}

{% step %}
#### Add a user

Select **Add**.

Enter the user's name.

Select **OK**.
{% endstep %}
{% endstepper %}

### Figure 9.1 – Group Members Tab

Insert Screenshot:

87\_Group\_Members\_Tab.png

### Figure 9.2 – User Added to Group

Insert Screenshot:

88\_IT\_Group\_Membership.png

Once the user appears in the Members list, the group membership has been successfully applied.

### Method Two: Using the User's Member Of Tab

Another way to manage group membership is through the user account itself.

Instead of starting with the group, administrators can start with the user.

To view or modify group memberships:

{% stepper %}
{% step %}
#### Locate the user account

Locate the user account.
{% endstep %}

{% step %}
#### Open user properties

Right-click the user and select **Properties**.
{% endstep %}

{% step %}
#### Select Member Of

Select the **Member Of** tab.
{% endstep %}

{% step %}
#### Add a group

Select **Add**.

Choose the appropriate security group.

Select **OK**.
{% endstep %}
{% endstepper %}

### Figure 9.3 – Member Of Tab

Insert Screenshot:

89\_User\_Member\_Of\_Tab.png

This method is useful when troubleshooting because it displays all of the groups a user belongs to in one location.

### Which Method Should You Use?

A common beginner question is:

> Which method is better?

The answer depends on what you are trying to accomplish.

If you are adding multiple users to the same group, using the group's Members tab is usually faster.

If you are troubleshooting a specific user's access, the Member Of tab is often more useful because it displays all group memberships assigned to that user.

Both methods accomplish the same goal.

### How Can I Tell If It Worked?

After adding a user to a group, it is important to verify that the change was applied successfully.

You can verify group membership by:

* Viewing the group's Members tab
* Viewing the user's Member Of tab

If the user appears in either location, the membership was successfully added.

Taking a few moments to verify your work can help prevent future access issues.

### A Common Beginner Mistake

One common mistake is assigning permissions directly to users whenever possible.

While this may work in a very small environment, it quickly becomes difficult to manage as the organization grows.

A better approach is:

1. Assign permissions to groups.
2. Add users to groups.

This keeps Active Directory organized and makes access management much easier.

### Why This Matters

Security groups are one of the most important tools in Active Directory because they simplify permission management.

Understanding how to add users to groups helps administrators manage access efficiently and reduce the amount of time spent assigning permissions individually.

### Chapter Summary

In this chapter, you learned two different ways to add users to security groups and how to verify that memberships were applied successfully.

You also learned why organizations use group-based access management instead of assigning permissions directly to individual users.

In the next chapter, you'll learn several Active Directory best practices and review common troubleshooting tips that every new IT professional should know.

## Chapter 10: Best Practices and Quick Reference

### You've Learned the Basics. Now What?

By this point in the guide, you've learned how to:

* Navigate Active Directory Users and Computers (ADUC)
* Create user accounts
* Reset passwords
* Unlock user accounts
* Create security groups
* Add users to security groups

These are some of the most common tasks performed by help desk technicians and junior system administrators.

Knowing how to perform these tasks is important. Learning how to perform them consistently, securely, and efficiently is what helps you grow as an IT professional.

This chapter covers several best practices that can help you avoid common mistakes and work more confidently in Active Directory.

### Start with the Simplest Explanation First

When a user reports a problem, it can be tempting to assume the worst.

Try not to.

Many Active Directory issues are caused by simple things:

* The password was entered incorrectly.
* The account is locked.
* The account is disabled.
* The user is not a member of the correct security group.
* The password was recently changed.

Before making changes, take a moment to understand the actual problem.

A short conversation with the user often saves more time than immediately changing settings and hoping for the best.

### Follow the Principle of Least Privilege

One of the most important security concepts in IT is called the Principle of Least Privilege.

This simply means that users should only receive the access they need to perform their job and nothing more.

For example, an employee in the Sales department should not automatically receive access to resources used exclusively by the IT department.

A good habit to remember is:

> Give users the access they need today, not the access they might need someday.

Following this principle helps improve security and keeps access management organized.

### Disable Accounts Before Deleting Them

One common beginner mistake is immediately deleting user accounts when an employee leaves a company.

In many situations, disabling the account is the better option.

When an account is disabled:

* The user can no longer sign in.
* Group memberships remain intact.
* The account can be re-enabled later if needed.
* Historical information is preserved.

### Figure 10.1 – Disabled User Account

Insert Screenshot:

95\_Brad\_Cassidy\_Disabled\_Dialog.png

Imagine an employee leaves Palmetto Technology Solutions and returns several weeks later.

If the account was disabled, an administrator can simply re-enable it.

If the account was deleted, the administrator would need to recreate the account, restore permissions, and rebuild group memberships.

Unless company policy requires immediate removal, disabling an account is often the safer choice.

### Verify Your Work

One habit that separates good administrators from great administrators is verification.

After making a change, take a few moments to confirm it worked correctly.

Examples include:

* Verify that a new user account appears in ADUC.
* Verify that a password reset completed successfully.
* Verify that a user was added to the correct security group.
* Verify that a disabled account can no longer sign in.

Making a change is only half of the task.

Verifying the change is equally important.

### Using PowerShell for Quick Verification

Throughout this guide, most administrative tasks were completed using Active Directory Users and Computers.

Another tool administrators frequently use is PowerShell.

PowerShell can quickly verify information stored in Active Directory.

For example:

```powershell
Get-ADUser -Filter * | Select Name
```

### Figure 10.2 – PowerShell User Verification

Insert Screenshot:

102\_Get\_ADUser\_Command.png

This command displays user accounts found within Active Directory.

At this stage, you do not need to memorize PowerShell commands. Simply knowing that PowerShell exists as a verification tool is a good place to start.

### Quick Troubleshooting Checklist

When troubleshooting common Active Directory issues, start with the basics.

#### A User Cannot Sign In

Ask yourself:

* Is the username correct?
* Is the password correct?
* Is the account locked?
* Is the account disabled?
* Was the password recently changed?

#### A User Cannot Access a Resource

Ask yourself:

* Is the user in the correct security group?
* Was the user accidentally removed from a group?
* Was the group membership applied correctly?

#### A New Employee Cannot Log In

Ask yourself:

* Was the account created successfully?
* Was a temporary password assigned?
* Was the user instructed to change their password at first logon?

Many support tickets can be resolved simply by checking these items before making major changes.

### A Few Final Tips

As you continue learning Active Directory, remember:

* Stay organized.
* Use consistent naming conventions.
* Use security groups whenever possible.
* Verify changes after making them.
* Take your time when troubleshooting.

Nobody learns Active Directory overnight.

Every administrator starts by creating users, resetting passwords, and learning from mistakes along the way.

The goal is not to memorize every feature in Active Directory.

The goal is to understand the fundamentals well enough to keep building your skills.

### Chapter Summary

In this chapter, you learned several Active Directory best practices and reviewed common troubleshooting techniques used by help desk technicians and system administrators.

You also learned how PowerShell can help verify information and why simple troubleshooting steps often solve the majority of support issues.

### Beginner FAQ

<details>

<summary>Do I Need to Memorize Everything in Active Directory?</summary>

No.

Most IT professionals do not memorize every feature in Active Directory.

Focus on understanding the core concepts covered in this guide:

* User accounts
* Password management
* Organizational Units (OUs)
* Security groups
* Group membership

As you continue using Active Directory, many tasks will become second nature.

</details>

<details>

<summary>What's the Difference Between an Organizational Unit and a Security Group?</summary>

This is one of the most common beginner questions.

An Organizational Unit (OU) is used to organize objects within Active Directory.

A Security Group is used to manage permissions and access.

A simple way to think about it is:

* OUs help keep Active Directory organized.
* Security Groups help control who can access resources.

Even though they may seem similar at first, they serve very different purposes.

</details>

<details>

<summary>Why Do Companies Use Security Groups Instead of Assigning Permissions to Individual Users?</summary>

Imagine a company hires ten new employees.

Assigning permissions individually would require administrators to configure access for every user separately.

Security groups make the process much easier.

Administrators assign permissions to the group and then add users to that group.

This reduces administrative work and helps maintain consistent access across departments.

</details>

<details>

<summary>What's the Difference Between Disabling and Deleting an Account?</summary>

A disabled account still exists in Active Directory but cannot be used to sign in.

A deleted account is permanently removed from Active Directory.

In many situations, disabling an account is the safer choice because the account can be re-enabled later if necessary.

Deleting an account should only be performed when it is no longer needed and company policy allows it.

</details>

<details>

<summary>If a User's Account Is Locked, Should I Always Reset the Password?</summary>

Not always.

Account lockouts and password resets are two different issues.

Sometimes the user simply entered the wrong password too many times and only needs the account unlocked.

Other times the user may also need a password reset.

Before making changes, identify the actual problem.

</details>

<details>

<summary>Why Do Users Have to Change Their Password at First Logon?</summary>

When an administrator creates or resets a password, the administrator knows that password.

Requiring the user to create a new password ensures that only the user knows the final password.

This helps improve security and follows common administrative best practices.

</details>

<details>

<summary>How Do I Know If My Changes Worked?</summary>

A good habit is to verify your work after making changes.

For example:

* Confirm that a new user account appears in ADUC.
* Confirm that a password reset completed successfully.
* Confirm that a user was added to the correct security group.
* Confirm that a user appears in the appropriate group membership list.

Never assume a change worked.

Taking a few moments to verify your work can prevent future issues.

</details>

<details>

<summary>What Is the Most Important Thing to Remember as a Beginner?</summary>

Take your time.

Nobody becomes an Active Directory expert overnight.

Every administrator starts by learning how to create users, manage passwords, organize accounts, and troubleshoot common issues.

Focus on understanding the fundamentals before worrying about advanced features.

A strong understanding of the basics will make everything else easier to learn as your skills continue to grow.

</details>

## Conclusion

Active Directory is one of the most widely used identity and access management systems in business environments today.

Throughout this guide, you learned how to navigate Active Directory Users and Computers, create and manage user accounts, reset passwords, unlock accounts, create security groups, and manage access through group membership.

Using the fictional environment at Palmetto Technology Solutions, you worked through many of the same tasks that help desk technicians and junior system administrators perform on a regular basis.

While Active Directory includes many advanced features that were not covered in this guide, understanding the fundamentals is the first step toward becoming comfortable with user and access management.

The goal of this guide was not simply to explain where to click, but to explain why these tasks matter, how they support users, and how they help keep an organization secure and organized.

Whether you are preparing for a help desk position, building your technical skills, or exploring system administration for the first time, the concepts covered in this guide provide a strong foundation for continued learning.

Remember to focus on the basics, take your time when troubleshooting, and continue building your skills through practice and hands-on experience.

Every experienced administrator started as a beginner, and every new skill begins with understanding the fundamentals.

Good luck on your continued journey in information technology.
