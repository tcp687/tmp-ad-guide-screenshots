# 📖 Chapter 8 - Creating and Managing Security Groups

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

![Figure 8.1 – New Group Window](../.gitbook/assets/85_IT_Users_Group_Configuration.png)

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

![Figure 8.2 – Security Groups Created](../.gitbook/assets/86_All_Security_Groups_Created.png)

If the new group appears within Active Directory Users and Computers, the group has been successfully created.

### Why Companies Use Security Groups

A common beginner question is:

> Why not just give permissions directly to users?

While that approach may work in a small environment, it becomes difficult to manage as the organization grows.

Imagine hiring ten new Sales employees.

Without security groups, permissions would need to be assigned to each employee individually.

With security groups, an administrator only needs to add the employees to the Sales\_Users group.

The permissions have already been assigned to the group, so access management becomes much easier.

{% hint style="warning" %}
**A Common Beginner Mistake**

One mistake beginners often make is assigning permissions directly to individual users whenever possible.

While this works, it quickly becomes difficult to track and manage.

A better approach is:

1. Assign permissions to groups.
2. Add users to groups.

This method is easier to manage, easier to troubleshoot, and follows common Active Directory best practices.
{% endhint %}

{% hint style="info" %}
**Why This Matters**

Security groups are one of the most important tools in Active Directory.

They help administrators manage permissions efficiently, maintain consistency, and reduce administrative overhead.

Understanding how security groups work is an important step toward managing user access in a professional environment.
{% endhint %}

{% hint style="success" %}
**Chapter Summary**

In this chapter, you learned what security groups are, why organizations use them, and how to create and verify a new security group in Active Directory.

In the next chapter, you'll learn how to add users to security groups and use group membership to manage access more effectively.
{% endhint %}
