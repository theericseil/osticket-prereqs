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

<h3>Part 1- Deploy The Azure VM</h3>

Objective: To create a Windows Server that hosts IIS, PHP, MySQL, and osTicket.

1. Login into the Microsoft Azure account,
2. Create a virtual machine < Select it under a resource group (run by a subscription)
3. Imbound import rules: Allow RDP (TCP 3389)

<h3>Part 2- Prepare The Windows Server</h3>

Objective: Download installers under the virtual machine

Create a file called C://Labfiles to save all files and programs required for OSticket

<h3>Part 3- Install IIS & CGI</h3>

Objective: Install Internet Information Services (IIS) & CGI to enable OSTicker to run

1. Open Server Manager.
2. Select Manage > Add Roles and Features.
3. Before You Begin, select Next.
4. Choose Role-based or feature-based installation, then select Next.
5. Select the local server, then select Next.
6. Select Web Server (IIS). When prompted, select Add Features.
7. Continue to Role Services. Expand Web Server > Application Development and enable CGI.
8. Complete the wizard and wait for installation to finish.
9. Open Edge and browse to: http://localhost


<h3>Part 4- Install The IIS & PHP prequisites</h3>

Objective: Install the Windows component that PHP & osTicket will run on

1. Download VC++runtime file
2. Download URL Rewrite file
3. Download PHP Manager file

<h3>Part 5- Install and configure PHP 8.4.17</h3>

Objective: Place the supplied PHP runtime in C:\PHP, Create php.ini, and register PHP with IIS.

1. Download the PHP folder (via Google Drive)
2. Create the folder on the VM: C:/PHP
3.  Extract the downloaded PHP package so the PHP files are directly inside C:\PHP. 
When finished, these files should exist:

C:\PHP\php.exe

C:\PHP\php-cgi.exe

C:\PHP\php.ini-production

C:\PHP\ext\php_mysqli.dll

Create the active PHP configuration file by copying:

C:\PHP\php.ini-production

to:

C:\PHP\php.ini

Open C:\PHP\php.ini in Notepad as Administrator.

Find the extension directory setting and ensure it reads:

extension_dir = "ext"

 Enable the following extensions by removing the leading semicolon (;) from each matching line in php.ini:

extension=curl

extension=fileinfo

extension=gd

extension=gettext

extension=intl

extension=mbstring

extension=mysqli

extension=openssl

extension=pdo_mysql

extension=zip




