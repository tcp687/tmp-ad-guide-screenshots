# 📖 Chapter 2 - Introduction to Active Directory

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

Group Policy allows administrators to apply settings and rules across an organization (Microsoft, 2024).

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

{% hint style="info" %}
**Why This Matters**

As an IT technician or help desk professional, many of the tasks you perform will involve Active Directory.

Common tasks include:

* Creating new user accounts
* Resetting passwords
* Unlocking accounts
* Managing security groups
* Updating user information
* Assigning permissions

Understanding these basic concepts now will make the hands-on tasks in the remaining chapters much easier to follow.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned the basic concepts behind Active Directory and how Palmetto Technology Solutions uses it to manage employees and resources.

In the next chapter, you'll open Active Directory Users and Computers (ADUC) and learn how to navigate the tool used to manage users, groups, and Organizational Units.
{% endhint %}
