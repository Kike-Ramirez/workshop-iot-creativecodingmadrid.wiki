# Raspberry PI 3
# Backend THINGSBOARD.IO Installation


## Pre-Installation

1. If not done before, update your system.
2. Check your java version is minimum 1.8.0_65, using:

`java -version`

3. If necessary, update java version or install it.

4. Install POSGRESQL DATABASE if preferred (thingsboard uses an internal one, but this step is recommended)

* Install necessary packages and start database service:

`sudo apt-get install postgresql postgresql-contrib -y`
`sudo service postgresql start`


* If you want to create a new user for database, check: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04#using-postgresql-roles-and-databases

* Set a new PASSWORD for main user (postgres), check: https://blog.2ndquadrant.com/how-to-safely-change-the-postgres-user-password-via-psql/

`sudo su -i postgres`
`postgres=# \password`
`Enter new password:`
`Enter it again:`
`postgres=#`

* Create to database and create THINGSBOARD DB.

`psql -U postgres -d postgres -h 127.0.0.1 -W`
`CREATE DATABASE thingsboard;`
`\q`

5. Download and Install Thingsboard platform

# Download the package
$ wget https://github.com/thingsboard/thingsboard/releases/download/v1.4/thingsboard-1.4.deb
# Install ThingsBoard as a service
$ sudo dpkg -i thingsboard-1.4.deb
# Update ThingsBoard memory usage and restrict it to 150MB in /etc/thingsboard/conf/thingsboard.conf
export JAVA_OPTS="$JAVA_OPTS -Dplatform=rpi -Xms256M -Xmx256M"
	
6. Configure Platform

Edit file using:

`sudo nano /etc/thingsboard/conf/thingsboard.yml`

* Comment ‘# HSQLDB DAO Configuration’ block.
* Uncomment ‘# PostgreSQL DAO Configuration’ block. Be sure to update the postgres databases username and password in the bottom two lines of the block (here, as shown, they are both “postgres”). 

7. Run Installation Script

# --loadDemo option will load demo data: users, devices, assets, rules, widgets.
sudo /usr/share/thingsboard/bin/install/install.sh --loadDemo

8. Start Service
sudo service thingsboard start

9. Test Service
In your browser, use the Raspberry IP to go to URL: http://RASPBERRYIP:8080/.
Once started, it may take up to 2 minutes to start.




