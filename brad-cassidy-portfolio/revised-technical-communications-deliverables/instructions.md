# 🛠️ Instructions

**Memo**

**To:** Alexandra Allen\
**From:** Brad Cassidy\
**Date:** November 8, 2026\
**Subject:** Transmittal of Instructions – Creating an Active Directory User Account

The attached document provides step-by-step instructions for creating a user account in Active Directory Users and Computers (ADUC), developed as part of my Technical Writing Project on Active Directory User and Access Management.

**Purpose:**\
These instructions were created to help beginning IT students and entry-level technicians create user accounts within a Windows Server 2022 Active Directory environment. The instructions provide a simple process that can be followed with minimal prior experience using Active Directory.

**Audience:**\
These instructions are intended for individuals with administrative access to a Windows Server 2022 domain controller and little to no experience using Active Directory Users and Computers.

**Scope:**\
The instructions cover creating a single user account within an Organizational Unit using Active Directory Users and Computers (ADUC).

**Design:**\
The instructions use numbered steps to guide users through the process in the correct sequence. Screenshots and special notices are also included to provide visual guidance and help users avoid common errors while creating a new account.

Please let me know if any additional information would be helpful.

### Creating a User Account in Active Directory Users and Computers

#### Overview

Active Directory Users and Computers (ADUC) is a Microsoft administration tool used to manage user accounts, groups, and organizational units within a Windows domain environment. User accounts allow individuals to access network resources and authenticate to the domain. The following instructions explain how to create a new user account in Active Directory.

#### Before You Begin

This process assumes you have:

* Administrative privileges
* Access to a Windows Server 2022 domain controller
* Active Directory Domain Services (AD DS) installed
* Access to Active Directory Users and Computers (ADUC)

#### Required Software

* Windows Server 2022
* Active Directory Users and Computers (ADUC)

#### Steps

{% stepper %}
{% step %}
#### Open the User Creation Menu

Open **Active Directory Users and Computers** and select the Organizational Unit (OU) where the new account will be created. Right-click the OU, select **New**, and then select **User**.
{% endstep %}

{% step %}
#### Enter User Information

Enter the user's first name, last name, and user logon name.

![Figure 1. Entering user account details in the New Object - User wizard.](<../.gitbook/assets/68_New_User_Information (1).png>)

_Figure 1. Entering user account details in the New Object - User wizard._

Click **Next** to continue.
{% endstep %}

{% step %}
#### Configure the Password

Enter and confirm the password for the new account.

Select **User must change password at next logon** and click **Next**.

{% hint style="info" %}
**Tip:** Use a strong password that includes uppercase letters, lowercase letters, numbers, and special characters.
{% endhint %}
{% endstep %}

{% step %}
#### Review and Create the Account

Review the information displayed on the summary screen. If all information is correct, click **Finish** to create the account.
{% endstep %}

{% step %}
#### Verify User Creation

Verify that the new user account appears within the selected Organizational Unit.

![Figure 2. Newly created user account displayed within the Employees Organizational Unit.](<../.gitbook/assets/71_Brad_Cassidy_User_Created (1).png>)

_Figure 2. Newly created user account displayed within the Employees Organizational Unit._

{% hint style="info" %}
**Note:** If the user account appears within the Organizational Unit, the account has been successfully created.
{% endhint %}
{% endstep %}
{% endstepper %}
