# osticket-prereqs
<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This outline goes over the presetup for installing the oSTicket system: Setting up a Microsoft Azure account, Setting up a virtual machine, then logging into the remote desktop, installing certain criteria to get the osTicket system up and running, then making sure things are connected and installed properly.

Reference: CourseCareers Lab Lab 1: Preinstallation & OSTicket System Setup

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows Server 2022

<h2>List of Prerequisites</h2>

- Microsoft Azure Account
- Virtual Machine (Setup via Azure)
 -Remote Desktop System (To login into the virtual machine)
- Specific programs (IIS, PHP, MySQL, rewrite, etc) installed inside Remote Desktop
  
<h2>Installation Steps</h2>

Part 1- Deploy The Azure VM

Objective: To create a Windows Server that hosts IIS, PHP, MySQL, and osTicket.

1. Login into the Microsoft Azure account,
2. Create a virtual machine < Select it under a resource group (run by a subscription)
3. Imbound import rules: Allow RDP (TCP 3389)

Part 2- Prepare The Windows Server

Objective: Download installers under the virtual machine

Create a file called C://Labfiles to save all files and programs required for OSticket


