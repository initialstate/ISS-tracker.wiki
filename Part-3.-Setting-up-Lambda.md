If you don't have AWS account and/or Lambda access yet, the process to getting both of those is easy but lengthy. The full [Amazon Getting Started docs](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) go over everything in detail, but here is a brief ordered overview with links to further explanation:

1. [Create an AWS account](https://docs.aws.amazon.com/lambda/latest/dg/setting-up.html#setting-up-signup) by going [here](https://aws.amazon.com/)
2. [Create an IAM admin group](https://docs.aws.amazon.com/lambda/latest/dg/setting-up.html#setting-up-iam) by signing in [here](https://console.aws.amazon.com/iam/), going **Groups** -> **Create New Group** -> name group (something like "Administrators") -> **Next Step** -> select "AdministratorAccess" policy -> **Next Step** -> **Create Group**
3. [Create an IAM user](https://docs.aws.amazon.com/lambda/latest/dg/setting-up.html#setting-up-iam) by signing in [here](https://console.aws.amazon.com/iam/) by choosing **Users** from the navigation pane -> **Create New Users** -> name the user "adminuser" -> **Create** -> Choose the user you just made -> **Groups** -> **Add User to Groups** -> check the box next to the "Administrators" group -> **Add to Groups** -> click on the **Security Credentials** tab -> **Sign-in Credentials** -> **Manage Password** -> **Assign custom password** -> enter password -> **Apply**
4. [Sign in as the new user](https://docs.aws.amazon.com/lambda/latest/dg/setting-up.html#setting-up-iam) by going to ```https://aws_account_number.signin.aws.amazon.com/console/```, replacing aws_account_number with [your account number](http://docs.aws.amazon.com/IAM/latest/UserGuide/console_account-alias.html) -> enter the username and password you just created
5. [Create a Hello World function if you want](https://docs.aws.amazon.com/lambda/latest/dg/get-started-create-function.html)

Now that you've set up your Lambda account, we can move on to streaming from it!

[<< Part 2: Initial State](Part-2.-Initial-State) - [Part 2: Running the Function](Part-2.-Running-the-Function)
