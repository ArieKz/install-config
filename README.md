# post-install-config

<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket Post-Installation Setup</h1>
This tutorial demonstrates the critical phase in post-installation setup, making the system fully functional. This is where the internal structuring and optimisation of the system is designed by configuring the intended users, roles, departments, and team configuration within the open-source help desk ticketing system osTicket.
<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Configuration steps</h2>

- Accessing the Admin Panel
- Designing Roles/Departments/Teams/Users
- Granting access for Ticket Creation/Read-Write
- Configuring SLA/Help Topics

<h2>Configuration Stages</h2>

<p>
<img width="1512" height="982" alt="Adding Role" src="https://github.com/user-attachments/assets/7c34195f-8bf2-4ff7-81f2-5021c434b1dc" />
</p>
<p>
We begin by configuring Access Control. This stage involves setting up "access masks" roles within departments to control which staff can view specific tickets. This should be done before  creating users or tickets to ensure secure access. We begin by defining specific permissions, such as the ability to view, read, delete, or transfer tickets, by granting access to agents within a desired department. For this lab, a master role titled Supreme Admin was created to grant accessibility permissions for all tasks.
</p>
<br />

<p>
<img width="1512" height="982" alt="Create department for SysAdmins" src="https://github.com/user-attachments/assets/a9c1c7bf-3793-492a-be09-8ed737550170" />
</p>
<p>
Configuration of the necessary Departments, Categorizing tickets, and setting access masks for staff members. Here, we categorize incoming tickets to control staff access based on the different Departments, such as the  SysAdmin, Help Desk, and any specialty departments that may be required within the company. This configuration stage helps to easily create and organize departments with preset permissions.
</p>
<br />

<p>
<img width="1512" height="982" alt="Configure teams, Admin Panel, agents, teams(pull agents from different departments) Online Banking" src="https://github.com/user-attachments/assets/6e43a642-e435-47fb-b20b-5df42eefe84f" />
</p>
<p>
The configuration of Teams allows for the grouping of agents from different departments to handle specific issues or users, regardless of their primary department assignment. Allowing for the grouping of agents from within different departments to work together on desired issues.
</p>
<br />

<p>
<img width="1512" height="982" alt="Creating new Agent" src="https://github.com/user-attachments/assets/0b854ffc-c7ea-4024-a145-ae196b9d2c05" />
</p>
<p>
Here we can begin assigning roles and departments to specific agents, adding staff members, assigning them to departments, and defining their roles. I set two user profiles: one for a System administrator with full access permissions, and another for a help desk employee with restricted permissions to see how read/write access would change both the page layout and the accessibility of tickets during the sessions. Inputting the necessary personal information for the employees, including their name, email, phone number, and username for login credentials.  
</p>
<br />

<p>
<img width="1512" height="982" alt="SetJane-SystAdmin-SupremeAdmin access" src="https://github.com/user-attachments/assets/91f4fcfc-63a6-497e-8659-08ff6accad3c" />
</p>
<p>
Example of one user structure to grant access that was previously set while building the Roles and Departments. Agent Jane was assigned to the SystemAdmins Department, with full permission under the supreme admin access configuration, while John was granted limited access with the support role configuration and restricted access, allowing for view-only permissions.  
</p>
<br />

<p>
<img width="1512" height="982" alt="Configure users(customers) agentPane-users-addNew- Karen-Ken" src="https://github.com/user-attachments/assets/66dea712-ea26-48b8-9259-08f925dbea2b" />
</p>
<p>
After ensuring the system is ready to receive and process users, we begin to define how end-users or clients can register and interact with the system, allowing for user registration and importing user data. Uncheck "Registration Required" to allow unregistered users to submit tickets. 
</p>
<br />

<p>
<img width="1512" height="982" alt="Configure SLA-Sev-A-Grace Period: 1 hour-Schedule: 24:7" src="https://github.com/user-attachments/assets/8c638476-fffe-47dd-a453-3aac7d494c6c" />
</p>
<p>
SLA configuration based on pre-determined priority levels. This is where we set up categories for incoming tickets and Service Level Agreements to define expected resolution times. For Sev-A, the ticket is a top priority for accessing and troubleshooting. Reported issues that can impact a company's ability to function, such as loss of access to pertinent systems or services, require an immediate 24x7 response. SEV- A, the status as ACTIVE, the grace period as 1 hour, and the schedule as 24/7. </p>
<br />

<p>
<img width="1512" height="982" alt="Sev-B- Grace Period: 4 hours, Schedule: 24:7 " src="https://github.com/user-attachments/assets/95cbbdcf-067c-4faf-9ade-ec77116d78d0" />
</p>
<p>
The configuration for SEV- B priority level is set for a moderate business impact. Businesses are experiencing service interruptions, with sme workarounds. Businesses can continue with some loss of functionality. For this SLA, we set the name as SEV- B, the status as ACTIVE, the grace period to 4 hours, and the schedule to 24/7.  </p>
<br />

<p>
<img width="1512" height="982" alt="Sev-C-Grace Period: 8 hours, Business Hours" src="https://github.com/user-attachments/assets/ef66cabe-9040-46c6-8228-60d3b7ae0fbd" />
</p>
<p>
The configuration for SEV_C is set at a low-level priority.  Involving tickets with a low-impact issue and minimal business disruption. Tickets that are typically addressed during local business hours may take several days to resolve.SEV- C,  status as ACTIVE, grace period as 8 hours, and schedule set at Monday-Friday 8am-5pm Business Hours.</p>
<br />

<p>
<img width="1512" height="982" alt="Configure Help topics-for UserTicketCreation-admin panel- manage- help topics Business critical outages Personal computer issues Equipment request Password reset Other" src="https://github.com/user-attachments/assets/a10202d3-55ce-46e4-ac28-8817779c7b51" />
</p>
<p>
The final stage in osTicket configuration is structuring Help Topics, which allows the creation of specific, selectable categories for user tickets. Each Help Topic can be mapped to a specific department as well as priorities based on the topic chosen by the user. Proper configuration of Help Topics significantly reduces manual ticket sorting and helpdesk triage time.</p>
<br /># Configuration Stages




