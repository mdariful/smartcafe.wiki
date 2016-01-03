
[Source](http://ubuntuportal.com/2012/02/an-easy-step-by-step-to-installing-and-running-roundcube-webmail-on-ubuntu-linux-mint.html "Permalink to An Easy Step-by-Step to Installing and Running Roundcube Webmail on Ubuntu/Linux Mint")

# An Easy Step-by-Step to Installing and Running Roundcube Webmail on Ubuntu/Linux Mint

**![An Easy Step-By-Step to Installing and Running Roundcube Webmail on Ubuntu-Linux Mint-roundcube webmail][1]RoundCube Webmail** is a free and open source Webmail with browser-based multilingual IMAP client packed with plenty of AJAX goodness. RoundCube Webmail comes with an application-like user interface and provides full functionality you expect from an email client, address book, folder manipulation, including MIME support, message searching and spell checking.

interesting and unique about RoundCube Webmail is that it is lightweight, lightning fast and easy to use. During your webserver supports PHP 5 and MySQL, you will be able to install RoundCube Webmail on your site and access it on your domain. you should know: RoundCube Webmail installation is relatively easy and fast. more clearly about how to install RoundCube Webmail, you can follow the guide to install RoundCube Webmail on Ubuntu / Linux Mint in below

On January 09, Roundcube project announce another release of the Roundcube webmail 0.7.1 and update brings some bug fixes and translation updates to the 0.7 stable release

### Here's Release features of RoundCube Webmail 0.7.1

* Available in over 70 languages
* Drag-&amp;-drop message management
* Full support for MIME and HTML messages
* Sophisticated privacy protection
* Compose messages with attachments
* Multiple sender identities
* Full featured address book with groups and LDAP connectors
* Find-as-you-type address book integration
* Richtext/HTML message composing
* Forwarding messages with attachments
* Searching messages and contacts
* Threaded message listing
* IDNA support
* Spell checking
* IMAP folder management
* Shared/global IMAP folders
* Support for external SMTP server
* Support for access control lists (ACL)
* Built-in caching for fast mailbox access
* Unlimited users and messages
* Template system for custom skins
* Plug-in API for flexible exensions

## How to Install RoundCube Webmail on Ubuntu / Linux Mint

Before get started&nbsp;install RoundCube Webmail, you need to install a web server on Ubuntu (Apache, PHP, MySQL) called LAMP server, open terminal then running following commands:

    **sudo apt-get install lamp-server^**

After installing &nbsp;LAMP Server on ubuntu/Linux mint, you can now follow these instructions to install Roundcube Webmail on Ubuntu:

### **Step 1 :&nbsp;Creating A MySQL Database &amp; User**

Open the terminal and run this command to log in to MySQL server (use the MySQL password you have entered during the installation of the LAMP Server):

    **mysql -u root -p**

Create a database for Roundcube Webmail &nbsp;Ex: _roundcubedb_

    **create database&nbsp;roundcubedb;**

Create MySQL user for access &nbsp;Roundcube Webmail&nbsp;&nbsp;(example:&nbsp;_usercube)_

    **create user usercube;**

Now Give user:&nbsp;_usercube_ a password

    **set password for 'usercube' = password('usercube');**

set &nbsp;privileges&nbsp;_usercube_&nbsp;to access database _roundcubedb_ using this command:

**grant all privileges on roundcubedb.* to 'usercube' identified by 'usercube';**

Now, Exit from MySQL server,by typing command:

    **exit**

### ****Step 2: Installing Roundcube Webmail****

In this case Roundcube Webmail will be installed in the directory_&nbsp;**/var/www/webmail.&nbsp;**_Download and extract archieve&nbsp;Roundcube Webmail&nbsp;to directory_&nbsp;**/var/www/webmail**_

    **cd /tmp &amp;&amp; wget -O roundcubemail-0.7.1.tar.gz http://goo.gl/zGnGZ**
    ****sudo tar -xzvf roundcubemail-0.7.1.tar.gz -C /var/www****
    **sudo mv /var/www/roundcubemail-0.7.1/ /var/www/webmail**

change ownership directory**_ /var/www/webmail/_**temp and&nbsp;**_/var/www/webmail/logs _**to user and group&nbsp;****_www-data_ (****&nbsp;_www-data is user and group web server**)**_

    **sudo chown -R www-data.www-data /var/www/webmail/temp**
    **sudo chown -R www-data.www-data /var/www/webmail/logs**

Import database RoundCube to mysql server, login to mysql server then typing these command

    **mysql -u root -p roundcubedb &lt; /var/www/webmail/SQL/mysql.initial.sql **

To start the installation of Roundcube, open chrome or firefox browser, on address bar type :

    **http://localhost/webmail/installer/**

This is screenshot page installer&nbsp;Roundcube Webmail

![Roundcube Webmail Installer][2]

![Roundcube Webmail Installer - step 1][3]

Enter your own configuration you want to use (SMTP &amp; IMAP settings, etc.). If you want to manage your Gmail account with Roundcube Webmail, you can check this&nbsp;[page][4]&nbsp;for Gmail SMTP &amp; IMAP settings. Then scroll down and fill your MySQL database details you have already created:

![Roundcube Webmail Installer - step 2][5]

![Roundcube Webmail Installer - step 3][6]

Download file _main.inc.php&nbsp;&amp;&nbsp;db.inc.php_ and copy to directory_&nbsp;/var/www/webmail/config_

    **sudo cp&nbsp;main.inc.php db.inc.php /var/www/webmail/config**

Installation&nbsp;Roundcube Webmail&nbsp;complete, remove the directory /var/www/webmail/installer:

    **sudo rm -rf &nbsp;/var/www/webmail/installer**

Roundcube Webmail ready to use, Access Roundcube Webmail via browser (**http://localhost/webmail/**) then sign in using your email (Gmail, Yahoo, etc.)

![Roundcube Webmail :: Welcome to Roundcube Webmail - login][7]

This screenshot&nbsp;Roundcube Mail Inbox

**![Roundcube Webmail :: Inbox -][8]**

Done. RoundCube Webmail with browser-based&nbsp;now available on ubuntu/linux mint…:)

[1]: http://ubuntuportal.com/wp-content/uploads/An-Easy-Step-By-Step-to-Installing-and-Running-Roundcube-Webmail-on-Ubuntu-Linux-Mint-roundcube-webmail.png "An Easy Step-By-Step to Installing and Running Roundcube Webmail on Ubuntu-Linux Mint-roundcube webmail"
[2]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Installer.png "Roundcube Webmail Installer"
[3]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Installer-step-1.png "Roundcube Webmail Installer - step 1"
[4]: http://goo.gl/5JWFt
[5]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Installer-step-2.png "Roundcube Webmail Installer - step 2"
[6]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Installer-step-3-1024x633.png "Roundcube Webmail Installer - step 3"
[7]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Welcome-to-Roundcube-Webmail-login.png "Roundcube Webmail :: Welcome to Roundcube Webmail - login"
[8]: http://ubuntuportal.com/wp-content/uploads/Roundcube-Webmail-Inbox-.png "Roundcube Webmail :: Inbox -"
  