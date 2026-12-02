# 📖 Chapter 3 - Navigating Active Directory Users and Computers (ADUC)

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

![Figure 3.1 – Active Directory Users and Computers](../.gitbook/assets/60_ADUC_Open.png)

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

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned how to open Active Directory Users and Computers and navigate the interface. You also learned the difference between default containers and Organizational Units and got a better understanding of how Active Directory objects are organized.

In the next chapter, you'll take a closer look at Organizational Units and learn how they help keep Active Directory organized.
{% endhint %}
