## **pgsql install**
## **install postgre, postgis, pgrouting**

[https://proyectosbeta.net/2018/05/postgis-2-4-en-ubuntu-18-04-lts-bionic-beaver/](https://proyectosbeta.net/2018/05/postgis-2-4-en-ubuntu-18-04-lts-bionic-beaver/)

[https://www.howtoinstall.me/ubuntu/18-04/postgresql-10-pgrouting/](https://www.howtoinstall.me/ubuntu/18-04/postgresql-10-pgrouting/)

> apt update

install posgresql, postgis

> apt install postgresql-10 postgresql-10-postgis-2.4 postgresql-10-postgis-scripts

Install pgrouting

> apt install postgresql-10-pgrouting

## **Create super user and db**

https://docs.postgresql.fr/8.2/app-createuser.html

Create superuser

> sudo -u postgres createuser -s -P user

Enter password for new role: xxxxx

Enter it again: xxxxx

Create database

> sudo -u postgres createdb -O user db_osm

Open db

> psql -h localhost -U user db_osm20190529

Password for user user: xxxxx

## **Install phppgadmin**

https://www.howtoforge.com/tutorial/ubuntu-postgresql-installation/#step-install-postgresql-phppgadmin-and-all-dependencies

Configure Apache Web Server

> apt install phppgadmin

> cd /etc/apache2/conf-available/

> nano phppgadmin.conf

Configure phpPgAdmin

> cd /etc/phppgadmin/

> nano config.inc.php

Find the line '$conf['extra_login_security'] = true;' and change the value to 'false' so you can login to phpPgAdmin with user postgres.

restart the PostgreSQL and Apache2 services

> systemctl restart postgresql

> systemctl restart apache2

Open phppgadmin

https://www.opentraveller.net/phppgadmin/

user: user

pwd: xxxxx

## **Add postgis and pgrouting extension to db**

Run sql command to osm_db data base

> CREATE EXTENSION postgis;

> SELECT postgis_full_version();

> CREATE EXTENSION pgrouting;

> SELECT * FROM pgr_version();

# **OSM data import**

## **Upload osm data**

Upload osm.bz2 file from http://download.geofabrik.de/

http://download.geofabrik.de/europe/andorra-latest.osm.bz2

> wget -O andorra-latest.osm.bz2 "http://download.geofabrik.de/europe/andorra-latest.osm.bz2"

## **Install osm2pgsql and import osm data into db**

http://www.volkerschatz.com/net/osm/osm2pgsql-usage.html

Install osm2pgsql

> apt-get install osm2pgsql

Import osm data to db_osm db

> osm2pgsql --slim -C 100 -d db_osm -U user -W -H localhost -P 5432 andorra-latest.osm.bz2

Password: xxxxx

Note it is possible to use .pgpass file so as to avoid to use password in the osm2pgsql line

[https://linuxandryan.wordpress.com/2013/03/07/creating-and-using-a-pgpass-file/](https://linuxandryan.wordpress.com/2013/03/07/creating-and-using-a-pgpass-file/)

> cd ~

> touch .pgpass

> nano .pgpass

localhost:5432:db_osm_routing:user:xxxxx

> chmod 0600 .pgpass

> osm2pgsql --slim -C 100 -d db_osm -U user -H localhost -P 5432 andorra-latest.osm.bz2

