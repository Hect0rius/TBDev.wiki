Hello and welcome !

You have come here to find out how to install TBDev on a Ubuntu server, well you have come to the right place :)

Firstly ssh into your server using the login details you got from your host and then type the following ::

`sudo apt-get update`
`sudo apt-get install mysql-server mysql-client nginx php-fpm git`

This will install our stack to convert our server into our php server, I use nginx to setup the web server as this software is used to manage high loads of traffic, you can use apache but that will not be covered here.

After you go through the install we left out one piece of software called phpmyadmin as this needed mysql-server to be installed, once you have installed the mysql-server package and gone through the install dialog then type the following to install phpmyadmin (using the root password you set before in the install of mysql-server) ::  
`sudo apt-get install phpmyadmin`

Then once complete you need to install TBDev, this is easy just simply change the directory to /var/www/html and then git clone the repository.

‘cd /var/www/html’
‘git clone https://github.com/Hect0rius/TBDev.git;’

Then cd into the include folder and open config.php