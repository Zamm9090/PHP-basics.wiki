How to install LAMP - wiki!

**Step: 1 Update the System**

$  sudo apt-get update    # To update Packages and their Dependencies.
$  sudo apt-get install apache2    # To install Apache Web Server
$  sudo dpkg -l apache2    # To verify apache2 package is installed or not
Now open the Web-Browser and enter “localhost” to check apache2 default page is showing or not.

**Step: 2 Install PHP Package**

$  sudo apt-get install libapache2-mod-php php    # To install php package
$  sudo dpkg -l php   # To check PHP package is installed or not
$  sudo /etc/init.d/apache2 restart    # To restart the apache2 service
Let’s go and delete the default page of Apache so we can create our own.

Open a terminal and type:
$>sudo rm /var/www/html/index.html

If you want to test that PHP is installed successfully into your system you can write and run a simple PHP script that will return to you the PHP information. So open the terminal and type:

$>sudo gedit /var/www/html/file.php

An empty document will open in gedit now just type the following and save the document.

<?php print_r (phpinfo()); ?>
        or
<?php phpinfo(); ?> 

Restart the web-server by typing:
$>sudo /etc/init.d/apache2 restart

Now, open the web browser and then enter “http://localhost/file.php”

You should now be able to see your first PHP page running.
You can edit this page at any time by typing:

$>sudo gedit /var/www/html/index.php

Have fun creating your web pages!

**Step: 3 Install Mysql Server Package**

$  sudo apt-get install mysql-server    # To install mysql-server
$  sudo dpkg -l mysql-server    # To check if mysql-server package is installed or not
$  mysql -u root -p    # To login mysql-server as a user root
  
mysql> create database usersdb;   # To create a database
mysql> show databases;   # To check our created database



