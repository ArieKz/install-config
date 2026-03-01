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

<h2>Configuration Stages</h2>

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
Creating the necessary Departments, unique and essential for your businesses. Navigate within the Admin Panel to the Agent Tab, and then Departments. Here we can ticket visibility, by createing different Departments for SysAdmin, Help Desk, and any specialty departments like networking departments that may be represented within the company. This configuration stage helps to easly create and organise deparments with preset perrmissions.
</p>
<br />

<p>
<img width="1512" height="982" alt="Configure teams, Admin Panel, agents, teams(pull agents from different departments) Online Banking" src="https://github.com/user-attachments/assets/6e43a642-e435-47fb-b20b-5df42eefe84f" />
</p>
<p>
Configure Teams
Admin Panel -> Agents -> Teams (Pull Agents from different Departments)
Online Banking
</p>
<br />

<p>
<img width="1512" height="982" alt="Creating new Agent" src="https://github.com/user-attachments/assets/0b854ffc-c7ea-4024-a145-ae196b9d2c05" />
</p>
<p>
within the Aadministration pannel we can set up agents accounts, defining settings in the agent dashboard adressing specifications in the account, access, permissions, and teams tabs. I set two user profies, one for a System administrator with full access permissions, and another for a help desk employee with restrricted permissions to see how read/write access would change the page layout and accessability of ftickets during the sessions. To do this I navigated to the account tab, giving the necessary personal information for the employees including their name, email, phone number, and username for login credentials.  
Configure Agents (workers)
Admin Panel -> Agents -> Add New
Jane (Dept: SysAdmins)
John (Dept: Support)
</p>
<br />

<p>
<img width="1512" height="982" alt="SetJane-SystAdmin-SupremeAdmin access" src="https://github.com/user-attachments/assets/91f4fcfc-63a6-497e-8659-08ff6accad3c" />
</p>
<p>
In the access panel we can adjust the selct department that the user is associated with granting them permissions periously set when establishing the depatements permisssions. Agnet Jane was assigned with the SystemAdmins Department, and set to have full permission wiht the supreme admin access. John was granted limited access with a suport role, and restriceted access allowing for view only permissions.  
</p>
<br />

<p>
<img width="1512" height="982" alt="Set in the online Banking department" src="https://github.com/user-attachments/assets/c38bf537-d1c2-4060-96eb-57422bb91202" />
</p>
<p>
In the teams tab agents can be pulled from different departments and organised by assigning them to available teams. These employees are able to access and focus on designated tasks assigned to that team, based off of the previously configured access and specifications set during earlier configuration. Jane was added to the online banking team, John was added to the support team.
</p>
<br />

<p>
<img width="1512" height="982" alt="Configure SLA-Sev-A-Grace Period: 1 hour-Schedule: 24:7" src="https://github.com/user-attachments/assets/8c638476-fffe-47dd-a453-3aac7d494c6c" />
</p>
<p>
Configure SLA allows for the ticket to be organised based off of a businesses pre detrermined emergemcy levels. For Sev-A the ticket is a top priority for accessing and troubleshooting. anything that can impact a companies ability to function, such as loss of access to pertanint systems or services are down, requiring an immediate 24x7 response.
In the administration panel we navigate to Manage and SLA. Here we can set the SLA name as SEV- A, the status as ACTIVE, grace period as 1 hour, and schedule as 24/7. 
</p>
<br />

<p>
<img width="1512" height="982" alt="Sev-B- Grace Period: 4 hours, Schedule: 24:7 " src="https://github.com/user-attachments/assets/95cbbdcf-067c-4faf-9ade-ec77116d78d0" />
</p>
<p>
Configureation for SEV- B pertains to moderate business impact, where business are experiencing sevice inturuptions but there are some workarounds allowing for business to continue with loss of functioning. For this SLA we set the name as SEV- B, the status as ACTIVE, grace period as 4 hour, and schedule still set as 24/7.  
</p>
<br />

<p>
<img width="1512" height="982" alt="Sev-C-Grace Period: 8 hours, Business Hours" src="https://github.com/user-attachments/assets/ef66cabe-9040-46c6-8228-60d3b7ae0fbd" />
</p>
<p>
Configurearion for SEV_C is a low level priority seen as having a low-impact issue with minimal business disruption, typically addressed during local business hours and may take several days to resolve. We set the name as SEV- C, the status as ACTIVE, grace period as 8 hour, and schedule set at Monday-friday 8am-5pm Business Hours.
Reddit
Reddit
 +2

Admin Panel -> Manage -> SLA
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

