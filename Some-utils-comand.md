`sudo apt-get install php5-cgi php5-cli php5-common php5-json php5-ldap php5-mysql php5-xmlrpc php5-xsl php5-oauth php5-fpm php5-geoip php5-imagick php5-imap php5-intl php5-mcrypt libapache2-mod-php5`

`sudo apt-get install phpmyadmin apache2-utils`

`a2dissite dominio.conf`

`a2ensite dominio.conf`

`groupadd namegroup`

`useradd -G ftpuser username`

`sudo a2enmod ssl`

`chown www-data:www-data forlder or file`

`sudo a2enmod expires`

`apachectl -t -D DUMP_MODULES`