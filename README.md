# post-install-config

<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket Post-Installation Setup</h1>
This tutorial demonstrates the critical phase in post-installation setup, making the system fully functional. This is where the internal structuring and optimisation of the system is designed by configuring the intended users, roles, departments, and team configuration within the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Configuration steps</h2>

- Log in/Accessing the Admin Panel
- Designing Roles/Departments/Teams/Users
- Granting access for Ticket Creation/Read-Write
- Configuring SLA/Help Topics

<h2>Lifecycle Stages</h2>

<p>
<img width="1512" height="982" alt="Adding Role" src="https://github.com/user-attachments/assets/7c34195f-8bf2-4ff7-81f2-5021c434b1dc" />
</p>
<p>
All configurations are done through the Admin Panel. Once inside the Admin Panel, navigate to the Agents tab, then to the Roles tab to add a new Configuration for a master Role called Supreme Admin, which is granted accessibility permissions set for all tasks.
</p>
<br />

<p>
<img width="1512" height="982" alt="Create department for SysAdmins" src="https://github.com/user-attachments/assets/a9c1c7bf-3793-492a-be09-8ed737550170" />
</p>
<p>
Creating the necessary Departments unique and essential for your businesses, navigate within the Admin Panel to the Agent Tab, and then Departments. Here we can create Departments for SysAdmin, Users, and any specialty departments represented in the company to add users to. This helps to easly to organise employees 
Configure Departments (Ticket Visibility, Help Desk vs SysAdmins, vs Networking)
Admin Panel -> Agents -> Departments
SysAdmins

</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Configure Teams
Admin Panel -> Agents -> Teams (Pull Agents from different Departments)
Online Banking
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Allow anyone to create tickets
Admin Panel -> Settings -> User Settings (UNCHECK: unregistered users can create tickets)
Registration Required: Require registration and login to create tickets 

</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Configure Agents (workers)
Admin Panel -> Agents -> Add New
Jane (Dept: SysAdmins)
John (Dept: Support)
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Configure SLA
Admin Panel -> Manage -> SLA
Sev-A (Grace Period: 1 hour, Schedule: 24/7)
Sev-B (Grace Period: 4 hours, Schedule: 24/7)
Sev-C (Grace Period: 8 hours, Business Hours)

</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Configure Help Topics (For when users create a ticket)
Admin Panel -> Manage -> Help Topics
Business Critical Outage
Personal Computer Issues
Equipment Request
Password Reset
Other

</p>
<br /># ticket-lifecycle

Access Control: This stage involves setting up "access masks" (departments) to control which staff can view specific tickets.
Roles: Defining what actions agents can take (e.g., "Supervisor" or "View Only").

Agents: Adding staff members, assigning them to departments, and defining their roles.
Teams: Grouping agents from different departments to work together on specific issues.
Departments: Categorizing incoming tickets to control staff access.
Users (Customers): Setting up the customer directory, allowing registration, or importing user data.
Help Topics: Mapping user inquiries to specific departments and priorities.
SLA Plans: Defining service level agreements for ticket response times.


Agents (Staff): Creating accounts for "representatives" or "workers" who will respond to and resolve tickets.
Teams: Grouping agents from different departments to handle specific issues or users, regardless of their primary department assignment.
Departments: Categorizing tickets and setting access masks for staff members.
Roles: Defining specific permissions (e.g., ability to delete or transfer tickets) granted to agents within their departments.
Users (Customers): Configuring how end-users or clients can register and interact with the system.
Help Topics & SLAs: Setting up categories for incoming tickets and Service Level Agreements to define expected resolution times.

