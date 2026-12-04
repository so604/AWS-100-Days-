# AWS IAM – Identity and Access Management

## 1. What is IAM?

IAM stands for Identity and Access Management.

AWS IAM is a service that helps us securely manage access to AWS resources.

It controls:
- Who can access AWS?
- Which AWS services can they access?
- What actions can they perform?

**Example:**

Suppose a company has 5 employees. The company wants:
- Employee 1 to access EC2.
- Employee 2 to access S3.
- Employee 3 to access RDS.

Using IAM, we can provide different permissions to different employees.

## 2. What is an IAM User?

An IAM User is an identity created inside an AWS account for a person or application that needs access to AWS resources.

An IAM User can have:
- Username
- Console password (if console access is enabled)
- Access keys (if programmatic access is needed)
- Permissions

## 3. What is IAM Policy?

An IAM Policy is a document that defines permissions.

It specifies:
- Which actions are allowed or denied.
- Which AWS resources can be accessed.

Example:
An IAM Policy can allow a user to start and stop EC2 instances without giving permission to delete them.

## 4. What is IAM Group?

An IAM Group is a collection of IAM Users.

Example:

A company has 10 developers. Instead of assigning the same permissions individually, we can create a Developers group and attach a policy to it.

All users in that group receive the group's permissions.

## 5. What is IAM Role?

An IAM Role is an identity that provides temporary credentials to trusted users or AWS services.

Example:

An EC2 instance needs to access an S3 bucket. We can attach an IAM Role to the EC2 instance instead of storing AWS access keys inside it.



## 6. Benefits of IAM

1. Secure access management.
2. User-level permissions.
3. Centralized access control.
4. Better security.
5. Least privilege access.

## 7. Best Practices

- Enable MFA for the root user.
- Avoid using the root user for daily tasks.
- Give only required permissions.
- Never share passwords or access keys.
- Use IAM Roles for AWS workloads whenever possible.