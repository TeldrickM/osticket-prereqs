<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket – Prerequisites and Installation</h1>

This lab walks through installing the open-source help desk ticketing system **osTicket** on a Windows 10 virtual machine in Microsoft Azure, including every prerequisite it needs to run on IIS.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)
- PHP, MySQL, HeidiSQL

<h2>Operating Systems Used</h2>

- Windows 10 (21H2)

<h2>List of Prerequisites</h2>

- IIS with CGI enabled
- PHP Manager for IIS
- IIS URL Rewrite Module
- PHP (extracted to `C:\PHP`)
- Microsoft Visual C++ Redistributable
- MySQL Server
- HeidiSQL (database management)

<h2>Installation Steps</h2>

1. **Create the virtual machine.** In Azure, create a Windows 10 VM (2+ vCPUs) and connect to it with Remote Desktop.
2. **Enable IIS with CGI.** In *Control Panel → Programs → Turn Windows features on or off*, enable **Internet Information Services → World Wide Web Services → Application Development Features → CGI**. Confirm IIS works by browsing to `http://localhost`.
3. **Install PHP Manager for IIS** and the **IIS URL Rewrite Module**.
4. **Install PHP.** Create the folder `C:\PHP` and extract the PHP files into it.
5. **Install the Visual C++ Redistributable**, which PHP needs to run.
6. **Install MySQL** using a typical setup, then set a root username and password in the configuration wizard.
7. **Register PHP in IIS.** Open IIS Manager as an administrator, open **PHP Manager**, register `C:\PHP\php-cgi.exe`, and restart the server.
8. **Install osTicket.** Extract the osTicket download and copy the `upload` folder to `C:\inetpub\wwwroot`, then rename it to `osTicket`. Restart IIS.
9. **Enable the required PHP extensions.** In IIS go to *Sites → Default Web Site → osTicket → PHP Manager → Enable or disable an extension* and enable `php_imap.dll`, `php_intl.dll`, and `php_opcache.dll`.
10. **Prepare the config file.** Rename `C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php` to `ost-config.php`, then give it the permissions the installer needs (remove inheritance and grant access during setup).
11. **Create the database.** Install HeidiSQL, connect with the MySQL root account, and create a database named `osTicket`.
12. **Run the web installer.** Browse to `http://localhost/osTicket`, enter the helpdesk name, admin account, and the MySQL database details, then click **Install Now**.
13. **Clean up.** Delete `C:\inetpub\wwwroot\osTicket\setup` and set `ost-config.php` back to read-only.
14. **Verify.** Log in to the staff panel at `http://localhost/osTicket/scp/login.php` and open the user portal at `http://localhost/osTicket/`.

<h2>Next Steps</h2>

- [osTicket: Post-Installation Configuration](https://github.com/TeldrickM/Post-Installation-Configuration)
- [osTicket: Ticket Lifecycle Examples](https://github.com/TeldrickM/Ticket-Lifecycle-Examples)
