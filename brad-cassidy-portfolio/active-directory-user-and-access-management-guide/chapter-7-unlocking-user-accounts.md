# 📖 Chapter 7 - Unlocking User Accounts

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

![Figure 7.1 – Account Properties](../.gitbook/assets/94_User_Properties_Account_Tab.png)

Within the **Account** tab, an unlock option becomes available when the account is locked.

### Figure 7.2 – Unlock Account Option

![Figure 7.2 – Unlock Account Option](../.gitbook/assets/96_Unlock_Account_Option.png)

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

{% hint style="warning" %}
**A Common Beginner Mistake**

One common mistake is immediately resetting the password without checking if the account is locked.

While resetting the password may solve some sign-in problems, it does not automatically identify the actual cause of the issue.

Before making changes, take a moment to determine whether the problem is:

* A locked account
* A forgotten password
* A disabled account
* Another sign-in issue

Understanding the problem first often saves time and prevents unnecessary changes.
{% endhint %}

{% hint style="info" %}
**Why This Matters**

Account lockouts are a normal part of Active Directory administration.

Knowing how to identify and unlock locked accounts helps users get back to work quickly and reduces unnecessary downtime.

For many help desk technicians, account unlock requests are among the most common support tickets they handle.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned why Active Directory accounts become locked, how to identify a locked account, and how to safely unlock it.

You also learned the difference between unlocking an account and resetting a password, which is an important distinction for anyone supporting users in an Active Directory environment.

In the next chapter, you'll learn how to create and manage security groups, making it easier to manage permissions across multiple users.
{% endhint %}
