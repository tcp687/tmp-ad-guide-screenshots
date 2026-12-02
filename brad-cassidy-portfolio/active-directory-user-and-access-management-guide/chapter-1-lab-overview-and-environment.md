# 📖 Chapter 1 - Lab Overview & Environment

### Welcome

Before creating users, resetting passwords, and managing groups, it helps to understand the environment you'll be working in.

For this project, I created a Windows Server 2022 Active Directory environment for a fictional mid-sized company. The environment will be used throughout this guide to demonstrate the user and access management tasks that help desk technicians and junior administrators perform every day.

### What Is Active Directory?

Active Directory is Microsoft's directory service that helps organizations manage users, computers, passwords, groups, and access to resources from one central location (Microsoft, 2024).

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

![Screenshot 106 – Active Directory Lab Complete](../.gitbook/assets/106_Active_Directory_Lab_Complete.png)

The Local Server page confirms that Active Directory Domain Services and DNS are installed and operating correctly on DC01.

{% hint style="success" %}
**Chapter Summary**

In this chapter, you were introduced to the Active Directory environment used throughout the guide. In the next chapter, you'll learn the core Active Directory concepts that every new IT professional should understand before managing users and permissions.
{% endhint %}
