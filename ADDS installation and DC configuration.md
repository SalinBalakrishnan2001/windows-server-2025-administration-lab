# Active Directory Domain Services (AD DS) Installation and Configuration

## 1. Overview

Active Directory Domain Services (AD DS) is a Windows Server role used to manage users, computers, groups, and other resources in a domain environment.

In this phase, AD DS is installed on the Domain Controller VM (DC-VM), and a new domain is created for the lab environment.

## 2. Server Information

| Configuration | Value |
|---|---|
| Server Name | DC-VM |
| Operating System | Windows Server 2025 |
| Server Role | Active Directory Domain Services |
| Root Domain Name | domainvm.local |
| NetBIOS Domain Name | DOMAINVM |
| Static IP Address | 192.168.1.100 |

## 3. Installing Active Directory Domain Services

1. Open Server Manager.
2. Select **Manage → Add Roles and Features**.
3. In the Add Roles and Features Wizard, select **Role-based or feature-based installation**.
4. Select the local server (DC-VM).
5. On the Server Roles page, select **Active Directory Domain Services**.
6. Click **Add Features** when prompted.
7. Continue through the wizard and click **Install**.
8. Wait for the installation to complete.

## 4. Promoting the Server to a Domain Controller

After installing the AD DS role:

1. Open Server Manager.
2. Click the notification flag in the top-right corner.
3. Select **Promote this server to a domain controller**.
4. In the Deployment Configuration page, select **Add a new forest**.
5. Enter the root domain name:

   `domainvm.local`

6. Continue to the Domain Controller Options page.
7. Configure the required domain controller options and set a Directory Services Restore Mode (DSRM) password.
8. Continue through the DNS Options and Additional Options pages.
9. Review the database, log, and SYSVOL folder paths.
10. Review the configuration and click **Install**.

The server will restart automatically after successful promotion.

## 5. Domain Controller Verification

After restarting:

- Sign in using the domain administrator account.
- Open Server Manager and verify that AD DS and DNS roles are available.
- Open Active Directory Users and Computers.
- Verify that the `domainvm.local` domain is displayed.
- Use `ipconfig /all` or `get-netipaddress` to verify the server's network and DNS configuration.

## 6. Screenshots

![AD DS Installation](Screenshots/ADDS)
