Docker Bugzilla
===============

Configure a running Bugzilla system using Docker

## Features

* Running latest Centos
* Preconfigured with initial data and test product
* Running Apache2 and MySQL Community Server 5.6
* Code resides in `/var/www/html/bugzilla` and can be updated,
  diffed, and branched using standard git commands

## How to install Docker

Visit [Docker][docker] and get Docker up and running on your system. Optionally
you could install [Docker Compose](docker-compose)
to help with setting up a new container.

## How to build Bugzilla Docker image

To build a fresh image, just change to the directory containing the checked out
files and run the below command:

```bash
$ docker build -t bugzilla/bugzilla-dev .
```
## How to start Bugzilla Docker image

To start a new container (or rerun your last container) you simply do:

```bash
$ docker-compose up
```

This will stay in the foreground and you will see the output from `supervisord`. You
can use the `-d` option to run the container in the background.

To stop, start or remove the container that was created from the last run, you can do:

```bash
$ docker-compose stop
$ docker-compose start
$ docker-compose rm
```

## How to access the Bugzilla container

If you are using Linux, you can simply point your browser to
`http://localhost/bugzilla` to see the the Bugzilla home page.

The Administrator login is `admin` and the password is `password`.
You can use the Administrator account to creat other users, add products or
components, etc.

You can also login to the container using `docker exec -it bugzilla-dev su - bugzilla` command.
You can run multiple containers but you will need to give each one a different name/hostname
as well as non-conflicting ports numbers for httpd and vnc.

## Complete Setup Instructions

If you need to set up Bugzilla from scratch, follow these detailed steps:

### Step 1: Start the Docker containers
```bash
docker-compose up -d
```

### Step 2: Access the Bugzilla container
```bash
docker exec -it bugzilla-dev su - bugzilla
```

### Step 3: Create MySQL database and user
Connect to MySQL as root:
```bash
mysql -h localhost -u root
```

In the MySQL prompt, run these commands:
```sql
CREATE DATABASE bugs;
CREATE USER 'bugs'@'localhost' IDENTIFIED BY 'bugs';
GRANT ALL PRIVILEGES ON *.* TO 'bugs'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
exit
```

### Step 4: Test the new user connection
```bash
mysql -h localhost -u bugs -D bugs -p
```
(Enter password: `bugs` when prompted, then exit)

### Step 5: Run Bugzilla setup
Navigate to the Bugzilla directory and run the setup script:
```bash
cd /var/www/html/bugzilla
perl checksetup.pl
```

During the setup, you'll be prompted to create an administrator:
- Enter email address
- Enter login name  
- Enter real name
- Enter password (twice for confirmation)

### Step 6: Configure Parameters
1. Open your browser and go to: `http://localhost:8080/bugzilla/`
2. Login with your administrator account
3. Click on "Parameters" link in the footer
4. Set the `urlbase` parameter to: `http://localhost:8080/bugzilla/`
5. Review and configure other settings as needed
6. Save changes

Your Bugzilla instance should now be fully functional!

## TODO

* Enable SSL support.

[docker]: https://docs.docker.com/installation/
[docker-compose]: https://docs.docker.com/compose/install/
