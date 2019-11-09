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

Now create a new config file for nginx, sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/tbdev;
Copy the contents below into the the new config file via nano (sudo nano /etc/nginx/sites-available/tbdev;).
server {
        listen 80;
        listen [::]:80;
        root /var/www/html/tbdev;

        # Add index.php to the list if you are using PHP
        index index.php;

        server_name yourdoaminnamehere.com;

        location / {
                try_files $uri $uri/ =404;
        }
        location /include { deny all; }
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        }
        location /phpmyadmin {
               root /usr/share/;
               index index.php index.html index.htm;
               location ~ ^/phpmyadmin/(.+\.php)$ {
                       try_files $uri =404;
                       root /usr/share/;
                       fastcgi_pass unix:/run/php/php7.0-fpm.sock;
                       fastcgi_index index.php;
                       fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                       include /etc/nginx/fastcgi_params;
               }
               location ~* ^/phpmyadmin/(.+\.(jpg|jpeg|gif|css|png|js|ico|html|xml|txt))$ {
                       root /usr/share/;
               }
        }
        location /phpMyAdmin {
               rewrite ^/* /phpmyadmin last;
        }
}

You will see 2 fastcgi_pass, get your version via doing (ls -l /run/php;) and grab the .sock name (7.0.sock, 7.1.sock, 7.2.sock etc) then ammend the lines in the config.

then restart nginx do the following :
sudo service nginx reload;
sudo service nginx restart;


After you have restarted the nginx httpd, goto your domain name your selected, it might redirect to you to /tbdev in the url, that can be fixed by going into the config.

going into the config it will be line 95 of include/config.php and the value is $TBDEV['baseurl']. set this to https if you have a ssl certificate, you will have to setup that else where.

Then goto your domainname /phpmyadmin.
mine is http://tbdev.info/phpmyadmin, then login as root and your password you set in the above installation of mysql-server.

Make a new table called TBDEV or TRACKERNAME whatever lol, then goto import tab in phpmyadmin once you're in the database, upload the database, start with SQL/tb.sql first then upload the rest.

