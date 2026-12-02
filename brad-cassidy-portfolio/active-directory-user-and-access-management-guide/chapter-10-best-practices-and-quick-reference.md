# 📖 Chapter 10 - Best Practices and Quick Reference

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

![Figure 10.1 – Disabled User Account](../.gitbook/assets/95_Brad_Cassidy_Disabled.png)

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

![Figure 10.2 – PowerShell User Verification](../.gitbook/assets/102_Get_ADUser_Command.png)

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

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned several Active Directory best practices and reviewed common troubleshooting techniques used by help desk technicians and system administrators.

You also learned how PowerShell can help verify information and why simple troubleshooting steps often solve the majority of support issues.
{% endhint %}
