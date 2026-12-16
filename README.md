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


<img src="Images/virtual machines-03.png" alt="osTicket logo"/>
<img src="Images/virtual machines-02.png" alt="osTicket logo"/>
<img src="Images/virtual machines-01.png" alt="osTicket logo"/>

<h3>Part 2- Prepare The Windows Server</h3>

Objective: Download installers under the virtual machine

1.Create a file called C://Labfiles to save all files and programs required for OSticket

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

Save php.ini.

Open IIS Manager. Select the server name > PHP Manager > Register new PHP version.

 Browse to and select:
C:\PHP\php-cgi.exe

Open an elevated PowerShell window and run:
C:\PHP\php.exe -v

Then verify the modules you enabled:

C:\PHP\php.exe -m

Restart IIS:
iisreset

<h3>Part 6- Install MySQL 8.0</h3>

<img src="Images/osticket-post2.png" alt="osTicket logo"/>

Objective: Install the database engine osTicket will use.

1. Launch the installer.

2. Choose Server Only. This lab installs HeidiSQL separately, so no need for the full Developer Default package.

3. Select Execute and allow the installer to install MySQL Server.

4. Apply the configuration and finish the installer.

5. Open PowerShell and confirm the service is running:

   Get-Service MySQL80

<h3>Part 7- Create the osTicket database and application account</h3>

Objective: Use HeidiSQL to create a dedicated database & least-privilege account for osTicket.

1. Open HeidiSQL and create a new session.

2. Configure the session

3. Select Open to connect.

4. Open a new query tab and run the following SQL. Replace the placeholder password with a strong password you create for the application account:

CREATE DATABASE osticket
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER 'osticket_user'@'localhost'
  IDENTIFIED BY 'REPLACE_WITH_A_STRONG_PASSWORD';

GRANT ALL PRIVILEGES ON osticket.*

TO 'osticket_user'@'localhost';

FLUSH PRIVILEGES;

5. Create a second HeidiSQL session to test the new account:

6. Open the connection and confirm the osticket database is visible.

<h3>Part 8-Install the osTicket application files</h3>

Objective: Place osTicket under the IIS web root and prepare the configuration file.

1. Extract the ZIP file provided in the lesson

2. Inside the extracted osTicket package, locate the upload folder.

3. Copy the upload folder to:

C:\inetpub\wwwroot

4. Rename the copied upload folder to:

osTicket

5. Confirm the application now exists at:

C:\inetpub\wwwroot\osTicket

6. Open:

C:\inetpub\wwwroot\osTicket\include

7. Copy ost-sampleconfig.php and rename the copy to ost-config.php.

8. Temporarily grant IIS write access to ost-config.php:

Right-click ost-config.php > Properties > Security > Edit > Add.
Enter IIS_IUSRS and select Check Names.
Grant “Full Control” permission. 
Apply the change.

9.Restart IIS:

iisreset

10. Open Edge and browse to:

http://localhost/osTicket

<h3>Part 9- </h3>

Objective: Use the installer as a validation tool for IIS/PHP before creating the help desk.

Review the prerequisite page. Focus first on items marked as required. If an extension is missing:

1. Open C:\PHP\php.ini as Administrator.

2. Uncomment the matching extension line.

3. Save the file.

4. Run iisreset from an elevated PowerShell or Command Prompt.

5. Refresh the osTicket prerequisite page.

*At this point, the osTicket page should pop up as expected- Up & running. If it doesn't, review the troubleshooting guide to see why it's not

Checklist to ensure OSTicket database is running properly:

Azure VM is running and reachable through RDP.
1. IIS serves http://localhost.

2. PHP 8.4.17 is registered with IIS.

3. Required PHP extensions are enabled.

4. MySQL80 is running.

5. osticket database exists.

6. osticket_user can access the osticket database.

7. osTicket 1.18.2 is installed successfully.

8. Staff Control Panel login works.

9. End-user portal loads.

10. Setup directory is deleted.

11. Temporary write permission on ost-config.php has been removed.

<h2>End of Lab</h2>








