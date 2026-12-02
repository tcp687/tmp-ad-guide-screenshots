# 📖 Chapter 9 - Adding Users to Security Groups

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

![Figure 9.1 – Group Members Tab](../.gitbook/assets/87_Group_Members_Tab.png)

### Figure 9.2 – User Added to Group

![Figure 9.2 – User Added to Group](../.gitbook/assets/88_IT_Group_Membership.png)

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

![Figure 9.3 – Member Of Tab](../.gitbook/assets/89_User_Member_of_Tab.png)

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

{% hint style="warning" %}
**A Common Beginner Mistake**

One common mistake is assigning permissions directly to users whenever possible.

While this may work in a very small environment, it quickly becomes difficult to manage as the organization grows.

A better approach is:

1. Assign permissions to groups.
2. Add users to groups.

This keeps Active Directory organized and makes access management much easier.
{% endhint %}

{% hint style="info" %}
**Why This Matters**

Security groups are one of the most important tools in Active Directory because they simplify permission management.

Understanding how to add users to groups helps administrators manage access efficiently and reduce the amount of time spent assigning permissions individually.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned two different ways to add users to security groups and how to verify that memberships were applied successfully.

You also learned why organizations use group-based access management instead of assigning permissions directly to individual users.

In the next chapter, you'll learn several Active Directory best practices and review common troubleshooting tips that every new IT professional should know.
{% endhint %}
