# 📖 Chapter 6 - Resetting User Passwords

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

![Figure 6.1 – User Administration Menu](../.gitbook/assets/90_User_Administration_Menu.png)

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

![Figure 6.2 – Reset Password Dialog Box](../.gitbook/assets/91_Reset_Password_Window.png)

### Figure 6.3 – Password Reset Configuration

![Figure 6.3 – Password Reset Configuration](../.gitbook/assets/92_Reset_Password_Configuration.png)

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

![Figure 6.4 – Password Reset Successful](../.gitbook/assets/93_Password_Reset_Success.png)

A successful confirmation message indicates that the new password has been applied to the account.

### What Happens Next?

After the password has been reset, the user will sign in using the temporary password provided by the administrator.

If the **User must change password at next logon** option was selected, the user will immediately be prompted to create a new password before gaining access to company resources.

Once the password has been changed, the temporary password will no longer work.

{% hint style="warning" %}
**A Common Beginner Mistake**

One common mistake is assuming the job is finished as soon as the password is reset.

The user still needs the temporary password in order to sign in.

Administrators should securely provide the temporary password to the user and explain that they will be required to change it during the next sign-in.

Taking a moment to explain the process can prevent confusion and reduce follow-up support requests.
{% endhint %}

{% hint style="info" %}
**Why This Matters**

Password resets are one of the most common Active Directory tasks.

Being able to quickly locate an account, reset a password, and explain the next steps helps users get back to work faster and reduces downtime.

For many new IT professionals, password resets are often one of the first Active Directory responsibilities they handle independently.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned how to reset user passwords in Active Directory, assign temporary passwords, and require users to change their password at the next logon.

You also learned what happens after a password reset and how to avoid common mistakes when assisting users.

In the next chapter, you'll learn how to unlock user accounts and resolve another common issue frequently encountered by help desk technicians.
{% endhint %}
