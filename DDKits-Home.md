
DDKits docs

    1439 reads

DDKits is an open source development environment and a workflow tool based on Docker.
DDKits allows users to build more than one container under the same port using DNS domain control.
It integrates those environments with their hosting provider or continuous integration workflows.

With DDKits you can easily mimic your production environment on a local and it gives you the ability to setup, develop, pull and deploy your sites much faster. Dockerize your dev environments and tools on OSX, Windows and Linux.
​

 
Docker requires a 64-bit version of Ubuntu as well as a kernel version equal to or greater than 3.10. The default 64-bit Ubuntu 16.04 server meets these requirements.
Why to us DDKits with docker?

When you install DDKits, you can start creating your own apps and use 80/443 with all the environments. DDKits is an app that completely isolate development environments. Each environment contains the following: 

    Same port as your local host or Virtual machine
    Quick start with short questions about your new environment
    Fast installation of any new container or image
    Random backend port pick, which saves the trouble of making sure that the container's port is not used with another container. 
    Save yourself from proxy's issue and let DDKits set it up for you.
    You can create 10+ environments within the same machine.
    Create your DNS domains with any environment in the time of installation.
    Get Jenkins, Solr and PHPMyAdmin on each of the environments.

 
DDKits includes:

 

    DDKits proxy controller.
     Your web application with any platform of your choice.
    Jenkins with an easy domain access: jenkins.YOUR_DOMAIN.ddkits.site
    Solr with an easy domain access: solr.YOUR_DOMAIN.ddkits.site
    Redis cache system can be used by your application.

admin
Before starting

    319 reads

 

Docker, Docker Compose and Docker Machine must be installed on the system before using DDKits. (To save your self time, try to use Docker Toolbox)

 
Virtual Box
VirtualBox is a general-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use. 
For a thorough introduction to virtualization and VirtualBox, please refer to the online version of the VirtualBox User Manual's first chapter.
VirtualBox 5.2.10 platform packages

    Windows hosts - for technical reasons this package will be made available later
     OS X hosts
    Linux distributions
     Solaris hosts

 
Docker
 Is the world’s leading software container platform. Developers use Docker to eliminate “works on my machine” problems when collaborating on code with co-workers. Operators use Docker to run and manage apps side-by-side in isolated containers to get better compute density. Enterprises use Docker to build agile software delivery pipelines to ship new features faster, more securely and with confidence for both Linux, Windows Server, and Linux-on-mainframe apps.
 
Docker Composer
 Is a tool for defining and running complex applications with Docker. With compose, you define a multi-container application in a single file, then spin your application up in a single command which does everything that needs to be done to get it running.

Docker Machine
 Is a Docker tool which makes it really easy to create Docker hosts on your computer, on cloud providers and inside your own data center. It creates servers, installs Docker on them, then configures the Docker client to talk to them.

 
Docker Toolbox

 Is a legacy installer for Mac and Windows users. It uses Oracle VirtualBox for virtualization. For Macs running OS X El Capitan 10.11 and newer macOS releases, Docker for Mac is the better solution. For Windows 10 systems that support Microsoft Hyper-V (Professional, Enterprise and Education), Docker for Windows is the better solution.

 

* In case of other issue please contact us or report an issue in DDKits github
admin
Getting Started

    Add new comment
    3201 reads

Using Composer:

1- Open terminal:

2- Create a project using Composer create-project
composer create-project ddkits/cli <folder_name>

3- DDKits will automatically install and clone the base CLI into your home folder ~/.

4- DDkits will run install as one of the composer automatic installation
Localhost or Virtual host 

4.1- if you need localhost then no need to worry about Virtual Host 

4.2- If you are using different tools and containers that using default localhost, preferred to use Virtual host option

5- Check the command "ddk" after installing and proxy DDkits is running

 
Using github:

1- Open terminal and clone DDKits from github as below:
git clone https://github.com/ddkits/cli.git  PATH/TO/FOLDER

2- Run DDKits alias file in terminal, make sure you are in the same folder that you cloned the reposatory in. This step to add DDKits command " ddk " into your terminal:
cd  PATH/TO/FOLDER && source ddkits.alias.sh

3- After it finish, check your ddk by running the main command as below:
ddk

 
Using the zip file:

1- extract the content of the file into the folder that you want your site to load from:

2- Run DDKits alias file in terminal **make sure you are in the same folder that you cloned the reposatory in .**, this step to add DDKits command " ddk " into your terminal:
source ddkits.alias.sh

3- After it finish, check your ddk by running the main command as below:
ddk

 
Next:

Check your Docker, Docker-compose, docker-machine and DDKits installations by 

-In your terminal then: 

     docker -v && docker-compose --version && docker-machine -version  && ddk

Before DDKits Installation
Before DDKits Installation

Before start
Before start

-If DDKits  "ddk not found ", go to any DDKits project then:

    . ddkits.alias.sh

    OR
    ./ddkits.alias.sh

    OR
    . ./ddkits.alias.sh

-then run again the main command:

    ddk

 

- DDKits is a Unix base software which means it can be controled 100%.

To start your DDKits new website you need to begin your software first and install DDKits main containers first by 
ddk install

DDKits install
DDKits install

- then 
ddk start

 

- Drupal version only start it with composer by using the command below
ddk start com

 
admin
Contao installation

    Add new comment
    115 reads

DDKits Contao installation

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below
DDKITS Contao INSTALLATION
DDKITS Contao INSTALLATION

DDKITS Contao INSTALLATION
DDKITS Contao INSTALLATION

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked contao.dev)

DDKITS Contao INSTALLATION
DDKITS Contao INSTALLATION

Contao home directory :
contao-deploy/public
admin
DDKits Commands list

    Add new comment
    78 reads

 

 

 
Command
	
level1
	
level2
	
Description

 

ddk

 
	  	  	

 

Works as -help or -h, which shows all comands list with descriptions

ddk

 
	

install

 
	  	Setup DDKits system to start any environment (Must be within the same folder of your environment)

ddk

 
	

start

 
	  	Start a new enviroment (Must be within the same folder of your environment)

ddk

 
	

go

 
	  	Start DDKits VirtualBox

ddk

 
	

stop

 
	  	Stop DDKits VirtualBox and go back to default 

ddk

 
	

who

 
	  	

Retrive all your site information (ex. ports, ip, domain and more)

ddk

 
	

del

 
	  	Remove DDKits VirtualBox and go back to default 

ddk

 
	

start

 
	

com

 
	Start new environment with composer (Must be within the same folder of your environment)

ddk

 
	

rebuild

 
	  	Rebuild your environment (Must be within the same folder of your environment)

ddk

 
	

update

 
	  	Update your DDKits system and check if there is any update online

ddk

 
	

clean

 
	  	Delete orphaned Docker volumes

ddk

 
	

fix

 
	  	Restart all environments, used to fix all containers together

ddk

 
	

c

 
	  	Show all containers 

ddk

 
	

i

 
	  	Show all images

ddkrc

 
	

<container id>

 
	  	

Remove container(s) 

- for one container ddkrc <container id>

- for multiple containers ddkrc <container id1> <container id2> <container id3> ...

ddkri

 
	

<image id>

 
	  	

Remove Image(s)

- for one image ddkri <image id>

- for multiple images ddkri <image id1> <image id2> <image id3> ... 

ddk

 
	

rm

 
	  	Cleanup or Remove all extra containers on that folder only

ddk

 
	

rm

 
	all 	Remove all Containers and Images within your localhost or Virtual machine host 

ddk

 
	

rmn

 
	  	Clear all <none> containers and images

ddkc-DOMAIN

 
	  	  	

Each environment or domain will have a new command to get access to it. (ex. ddkc-laravel.dev . --> will get into the bin/bash of the server for laravel.dev)
ddkc-DOMAIN-admin 	  	Open PhpMyAdmin container
ddkc-DOMAIN-jen 	  	Open extra Jenkins container 
ddkc-DOMAIN-solr 	  	Open extra Solr container

 

 
admin
Database Information

    Add new comment
    46 reads

MariaDB is the main database that we are using for DDKits. To know your database port and IP address please make sure to save the ip address that it shows for you at the begging of your environmet installation

and for the port

ex. within Drupal 8 installation you must enter your DB host and port as below 

admin
Dockerize any installation with PHP7 or PHP5

    116 reads

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed, and choose LAMP/PHP5 or LAMP/PHP7
LAMP / PHP5 includes 

 

 

# apachectl -v

Server version: Apache/2.4.10 (Debian)

Server built:   Jun 20 2017 19:11:58

 

 

# php -v

PHP 5.6.30 (cli) (built: May 13 2017 01:21:10) 

Copyright (c) 1997-2016 The PHP Group

Zend Engine v2.6.0, Copyright (c) 1998-2016 Zend Technologies

    with XCache v3.2.0, Copyright (c) 2005-2014, by mOo

    with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2016, by Zend Technologies

    with Xdebug v2.5.4, Copyright (c) 2002-2017, by Derick Rethans

    with XCache Cacher v3.2.0, Copyright (c) 2005-2014, by mOo

 

# php --ini

Configuration File (php.ini) Path: /usr/local/etc/php

Loaded Configuration File:         (none)

Scan for additional .ini files in: /usr/local/etc/php/conf.d

Additional .ini files parsed:      /usr/local/etc/php/conf.d/docker-php-ext-bcmath.ini,

/usr/local/etc/php/conf.d/docker-php-ext-bz2.ini,

/usr/local/etc/php/conf.d/docker-php-ext-calendar.ini,

/usr/local/etc/php/conf.d/docker-php-ext-gd.ini,

/usr/local/etc/php/conf.d/docker-php-ext-intl.ini,

/usr/local/etc/php/conf.d/docker-php-ext-mcrypt.ini,

/usr/local/etc/php/conf.d/docker-php-ext-mysqli.ini,

/usr/local/etc/php/conf.d/docker-php-ext-opcache.ini,

/usr/local/etc/php/conf.d/docker-php-ext-pdo_mysql.ini,

/usr/local/etc/php/conf.d/docker-php-ext-soap.ini,

/usr/local/etc/php/conf.d/docker-php-ext-xcache.ini,

/usr/local/etc/php/conf.d/docker-php-ext-zip.ini,

/usr/local/etc/php/conf.d/ext-mongo.ini,

/usr/local/etc/php/conf.d/ext-xdebug.ini

 

 

# php -m

[PHP Modules]

bcmath

bz2

calendar

Core

ctype

curl

date

dom

ereg

fileinfo

filter

ftp

gd

hash

iconv

intl

json

libxml

mbstring

mcrypt

mongo

mysqli

mysqlnd

openssl

pcre

PDO

pdo_mysql

pdo_sqlite

Phar

posix

readline

Reflection

session

SimpleXML

soap

SPL

sqlite3

standard

tokenizer

XCache

XCache Cacher

xdebug

xml

xmlreader

xmlwriter

Zend OPcache

zip

zlib

 

[Zend Modules]

XCache

XCache Cacher

Xdebug

Zend OPcache

 
 
 
LAMP / PHP7 includes 

 

# apachectl -v

Server version: Apache/2.4.10 (Debian)

Server built:   Jun 20 2017 19:11:58

 

# php -v

PHP 7.0.20-1~dotdeb+8.2 (cli) ( NTS )

Copyright (c) 1997-2017 The PHP Group

Zend Engine v3.0.0, Copyright (c) 1998-2017 Zend Technologies

    with Zend OPcache v7.0.20-1~dotdeb+8.2, Copyright (c) 1999-2017, by Zend Technologies

    with Xdebug v2.5.1, Copyright (c) 2002-2017, by Derick Rethans

 

 

# php -m

[PHP Modules]

calendar

Core

ctype

curl

date

dom

exif

fileinfo

filter

ftp

gd

gettext

hash

iconv

json

libxml

mbstring

mcrypt

mysqli

mysqlnd

openssl

pcntl

pcre

PDO

pdo_mysql

Phar

posix

readline

Reflection

session

shmop

SimpleXML

sockets

SPL

standard

sysvmsg

sysvsem

sysvshm

tokenizer

wddx

xdebug

xml

xmlreader

xmlwriter

xsl

Zend OPcache

zip

zlib

 

[Zend Modules]

Xdebug

Zend OPcache

 

 

 



4- Open any browser and try to opend the domain that you picked for your environment 

5- Copy your platform files into the home directory within DDKits folder: (Copy your website files into a folder name public inside the lamp(7, 5)-deploy)
lamp5-deploy/public
lamp7-deploy/public
admin
DreamFactory installation

    Add new comment
    23 reads

DDKits DreamFactory installation

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked dreamf.dev)

5- In any DDKits environment DDKits software adds a new access to your containers with a simple access command ddkc-DOMAIN as our example here in command line :
ddkc-dreamf.dev
composer install --no-dev

 

If you chose to skip installing the MongoDB driver earlier type:

composer update—ignore-platform-reqs —no-dev

Once the command is finished running we will be ready to set up Dreamfactory.

php artisan dreamfactory:setup

 

You will be prompted to enter some information to connect to the database created earlier with the user and password you created.

Now that we’ve finished the installation let’s change permissions on a few directories. Remember the user we checked for with the ‘whoami’ command? That user will be required for this next step.

- check all permissions in your DDkits folder and make sure that you change the mag-deploy folder with all files inside into write and read for all. or by command line:
sudo chmod -R 777 mag-deploy

 

**- In case of any error or if a blank page with no errors please do the steps below
ddkc-DOMAIN
. installer.sh

 

Make sure to change all needed informaiton as you already built with DDKits

chmod -R 2775 storage/ bootstrap/cache/
php artisan cache:clear

exit
ddk fix

 

Magento home directory :
mag-deploy/public
admin
Drupal 7 installation

    Add new comment
    62 reads

DDKits Drupal 7 installation

 

Drupal is software that allows an individual or a community of users to easily publish, manage and organize a great variety of content on a website. Tens of thousands of people and organizations have used Drupal to set up scores of different kinds of web sites.
Drupal website »
Tags:

Linux Content Management Popular

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits Drupal 7 installation
DDKits Drupal 7 installation

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked drupal-7.dev)

DDKits Drupal 7 installation
DDKits Drupal 7 installation
DDKits Drupal 7  Drush

 

**- Without Drush, Drupal is hard to control, that's why DDKits allowing you to use drush from your localhost same as you are hosting your Drupal on your local folder without the need to create drush alias:

 
ddkd-DOMAIN

ex. 
ddkd-drupal-7.dev

 

 

To clear Drupal Cache:

drush without DDKits ==> drush cc all or drush clear-cache all 

drush with DDKIts ==> ddkd DOMAIN cc all or ddkd DOMAIN clear-cache all

ex. to clear the cahce of a DDKits project domain drupal-7.dev
ddkd-drupal-7.dev cc all

 

 

Drupal 7 home directory :
deploy/public
admin
Drupal 8 installation

    Add new comment
    14 reads

DDKits Drupal 8 installation

 

Drupal is software that allows an individual or a community of users to easily publish, manage and organize a great variety of content on a website. Tens of thousands of people and organizations have used Drupal to set up scores of different kinds of web sites.
Drupal website »
Tags:

Linux Content Management Popular

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked drupal-8.dev)

DDKits Drupal 8  Drush

 

**- Without Drush, Drupal is hard to control, that's why DDKits allowing you to use drush from your localhost same as you are hosting your Drupal on your local folder without the need to create drush alias:

 
ddkd-DOMAIN

ex. 
ddkd-drupal-8.dev

 

 

To clear Drupal Cache:

drush without DDKits ==> drush cr or drush cache rebuild

drush with DDKIts ==> ddkd DOMAIN cr or ddkd DOMAIN cache rebuild

ex. to clear the cahce of a DDKits project domain drupal-8.dev
ddkd-drupal-8.dev cr

 

 

DDKts Drupal 8 Installation
DDKts Drupal 8 Installation

Drupal 8 home directory :
deploy/public
admin
Elgg installation

    3 reads

DDKits Elgg installation

 

Elgg is an open, flexible social networking engine, designed to run at the heart of any socially-aware application. Building on Elgg is easy, and because the engine handles common web application and social functionality for you, you can concentrate on developing your idea. Elgg is open source. That means, when you use Elgg, you have the benefit of being part of a large developer community, with the security and stability that hundreds of eyes can provide. It's also headed and used by Curverider and its partners, so you can be assured that it's in commercial use and will cope with the demands of a popular application.
Tags:

Linux Social Networking

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKITS Elgg INSTALLATION
DDKITS Elgg INSTALLATION

DDKITS Elgg INSTALLATION
DDKITS Elgg INSTALLATION

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked elgg.dev)

DDKITS Elgg INSTALLATION
DDKITS Elgg INSTALLATION

Elgg home directory :
elgg-deploy/public
admin
Expression Engine installation

    Add new comment
    151 reads

DDKits Expression Engine installation

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKITS EEngine INSTALLATION
DDKITS EEngine INSTALLATION

DDKITS EEngine INSTALLATION
DDKITS EEngine INSTALLATION

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked ee.dev)

DDKITS EEngine INSTALLATION
DDKITS EEngine INSTALLATION

5- To start your installation just got to (YOURDOMAIN/admin.php)

DDKITS EEngine INSTALLATION
DDKITS EEngine INSTALLATION

Expression Engine home directory :
eeninge-deploy/public
admin
Jenkins installation

    Add new comment
    10 reads

DDKits Jenkins installation

 

Jenkins is an open source automation server written in Java. Jenkins helps to automate the non-human part of software development process, with continuous integration and facilitating technical aspects of continuous delivery. It is a server-based system that runs in servlet containers such as Apache Tomcat. It supports version control tools, including AccuRev, CVS, Subversion, Git, Mercurial, Perforce, ClearCase and RTC, and can execute Apache Ant, Apache Maven and sbt based projects as well as arbitrary shell scripts and Windows batch commands.
Joomla website »
Tags:

Windows Linux Content Management Popular  AD CD

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits Jenkins installation
DDKits Jenkins installation

DDKits Jenkins installation
DDKits Jenkins installation

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked jen.dev)

DDKits Jenkins installation
DDKits Jenkins installation

 

5.1- To get the passcode to unlock Jenkins, open the terminal and use the command below  :
ddkc-DOMAIN-pass

DDKits Jenkins installation
DDKits Jenkins installation

or

5.2- Open Jenkins folder (jenkins-deploy) in your DDKits installation folder, and go to secrets folder, then open the intialAdminPassword file and copy the passcode from it.

DDKits Jenkins installation
DDKits Jenkins installation

 

 

**- In case of an error when you open the domain as below:

DDKits Jenkins installation
DDKits Jenkins installation

please give jenkins more time if it didn't work after 2 mins then do the command below within the root folder of Jenkins DDKits installed in:
ddk rebuild

 

DDKits Jenkins installation
DDKits Jenkins installation

Joomla home directory :
jenkins-deploy/
admin
Joomla installation

    Add new comment
    41 reads

DDKits Joomla installation

 

Joomla! is one of the most powerful Open Source Content Management Systems on the planet. It is used all over the world for everything from simple websites to complex corporate applications. Joomla! is easy to install, simple to manage, and reliable.
Joomla website »
Tags:

Windows Linux Content Management Popular

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits Joomla Installation
DDKits Joomla Installation

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked ddkits-joomla.dev)

DDKits Joomla Installation
DDKits Joomla Installation

Joomla home directory :
jom-deploy/public
admin
Laravel installation

    Add new comment
    82186 reads

DDKits Laravel installation

 

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable, creative experience to be truly fulfilling. Laravel attempts to take the pain out of development by easing common tasks used in the majority of web projects, such as authentication, routing, sessions, and caching.Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable, creative experience to be truly fulfilling. Laravel attempts to take the pain out of development by easing common tasks used in the majority of web projects, such as authentication, routing, sessions, and caching.
Laravel website »
Tags:

Windows Linux Content Management Popular  PHP FRAMEWORK

 

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits Laravel Installation
DDKits Laravel Installation

 

4- After installation done, run the command below to make sure that your laravel cache cleared and the old log or laravel removed

 
ddkf-DOMAIN

5- Open any browser and try to opend the domain that you picked for your environment (our example here we picked ddkits-laravel.dev)

DDKits Laravel Installation
DDKits Laravel Installation

 

**- in case of an error in your laravel as below

DDKits Laravel Installation
DDKits Laravel Installation

- make sure to run the command below again and again till the version fixed
ddkf-DOMAIN

 

Laravel home directory :
ll-deploy/

 
admin
Magento installation

    Add new comment
    53 reads

DDKits Magento installation

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked magento.dev)

 

Because of Magento security purposes, they required to login into your account in magento.com first to finish the installation process

    The repo.magento.com repository, where Magento 2 and third-party component Composer packages are stored, requires authentication. To provide secure authentication, we enable you to generate a pair 32-character authentication tokens you can use to access the repository. You generate, access, and can also delete or regenerate your keys using Magento Marketplace.
    To get your authentication keys:

        Go to Magento Marketplace.
        Click Sign In and enter your login credentials.
        If you don’t have a free account, click Create an Account.
        After you log in, click My Access Keys as the following figure shows.
        Get your secure access keys on Magento Marketplace
        If you already have keys, use the Public Key as your user name and the Private Key as your password.
        To create a new key pair, click Create a New Access Key.
        The following figure shows an example.
        When prompted, enter a descriptive name to identify the key pair.
        Click Generate New.
        Use the Public key as your user name and the Private key as your password.

    Manage your authentiation keys
    You can optionally disable or delete authentication keys you created. For example, you can disable or delete keys for security reasons after someone left your organization.

        To disable keys: Click Disable. You can do this if you want to suspend use of your keys.
        To enable a previously disabled key: Click Enable.
        To delete keys: Click Delete.

    You cannot delete or disable keys you created by signing in to magento.com. To manage those keys:

        Log in to your magento.com account.
        In the top navigation bar, click Connect.
        In the left pane, click Secure keys.
        Access your keys
        Enable or disable the desired keys.

source: Magento Docs

5- Go to your DDKits project folder and open your terminal again, then run the command below and fill the information as the instructions above:
ddk com

 

- check all permissions in your DDkits folder and make sure that you change the mag-deploy folder with all files inside into write and read for all. or by command line:
sudo chmod -R 777 mag-deploy

 

Magento home directory :
mag-deploy/public
admin
SilverStripe installation

    Add new comment
    17 reads

DDKits SilverStripe installation

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked ss.dev)

**- the error above showing that you don't have localhost mysql and it's asking to make sure it's installed.

5- Make sure to change the Database fields and then recheck 

 

WordPress home directory :
ss-deploy/public
admin
Symfony installation

    Add new comment
    6 reads

DDKits Symfony installation

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

Symfony installation
Symfony installation

Symfony installation
Symfony installation

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked sym.dev)

DDKts Symfony Installation
DDKts Symfony Installation

 

WordPress home directory :
symfony-deploy/public
admin
Umbraco Installation

    Add new comment
    41 reads

DDKits Umbraco installation

** Umbraco version mmust be install on windows only, and this version is not owned or developed by DDKits, source of Umbraco  

 

    Adds Umbraco CMS v7.5.9 to the phila/umbraco image generated by the PhilA1/docker-umbraco repository.
    See kevinobee/docker-umbraco for source code.

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

 

3- Open any browser and try to opend the domain that you picked for your environment

 

Umbraco home directory :
um-deploy
admin
WordPress installation

    Add new comment
    71 reads

DDKits WordPress installation

 

WordPress is a semantic personal publishing platform (i.e., blog) with a focus on aesthetics, Web standards, and usability. It supports multiple users, categories, comments, bookmarklets, RSS syndication, several APIs, and weblogs.com ping, among other features.
WordPress website »
Tags:

Windows Linux Blogs Popular

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits WordPress Installation
DDKits WordPress Installation

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked ddkits-wp.dev)

DDKits WordPress Installation
DDKits WordPress Installation

WordPress home directory :
wp-deploy/public

 
admin
Zen Cart E-commerce Installation

    Add new comment
    58 reads

DDKits Zen Cart E-commerce installation

 

Zen Cart™ truly is the art of e-commerce; a free, user-friendly, open source shopping cart system. The software is being developed by group of like-minded shop owners, programmers, designers, and consultants that think e-commerce could be and should be done differently.
Zen Cart website »
Tags:

Linux eCommerce Solutions Popular

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKits Zen Cart E-commerce Installation
DDKits Zen Cart E-commerce Installation

DDKits Zen Cart E-commerce Installation
DDKits Zen Cart E-commerce Installation

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked zen.dev)

DDKits Zen Cart E-commerce Installation
DDKits Zen Cart E-commerce Installation

Zen Cart E-commerce home directory :
zenc-deploy/public
admin
Zend Framework installation

    11 reads

DDKits Zend Framework installation

 

Zend Framework is a collection of professional PHP packages with more than 158 million installations. It can be used to develop web applications and services using PHP 5.6+, and provides 100% object-oriented code using a broad spectrum of language features. Zend Framework uses Composer as a package dependency manager; PHPUnit to test all packages; and Travis CI as a Continuous Integration service. Zend Framework also follows PHP-FIG standards, and includes an implementation of PSR-7 for HTTP message interfaces (as shepherded by Matthew Weier O'Phinney, Zend Framework project lead).
Zend Framework website »
Tags:

Linux  Popular Framework PHP

 

 

1- Make sure DDKits software is installed
ddk install

2- Start your environment installation
ddk start

3- Fill all information needed as the image below

DDKITS Zend Framework INSTALLATION
DDKITS Zend Framework INSTALLATION

4- there are multiple choices need to be made by you within the installation phase, as below

4.1- you want this version to be a development or production version

DDKITS Zend Framework INSTALLATION
DDKITS Zend Framework INSTALLATION

4.2- What modules you want to include in your version if it's a prodcution version

DDKITS Zend Framework INSTALLATION
DDKITS Zend Framework INSTALLATION

- Open any browser and try to opend the domain that you picked for your environment (our example here we picked zend.dev)

DDKits Zend Framework INSTALLATION
DDKits Zend Framework INSTALLATION

Zend Framework home directory :
zend-deploy/public
admin
ownCloud installation

    Add new comment
    23 reads

DDKits ownCloud installation

 

1- Make sure DDKits software is installed
ddk install

 

2- Start your environment installation
ddk start

 

3- Fill all information needed as the images below

 

4- Open any browser and try to opend the domain that you picked for your environment (our example here we picked cloud.dev)

DDKits ownCloud
DDKits ownCloud

5- Click on Storage & database dropdown button, and change Configuration the database from SQL to MySql/MariaDB:

DDKits ownCloud
DDKits ownCloud

 

6- Fill all needed MySQL information, plus make sure to write your ddkits ip plus the port

DDKits ownCloud
DDKits ownCloud

 

7- after finish the installation process your ownCloud will ask you to change your ../public/data folder permissions.

DDKits ownCloud
DDKits ownCloud

 

7.1- in terminal go to your DDKits installation folder and use the command below:

chmod -R 0770 cloud-deploy/public/data 

 

DDKits ownCloud
DDKits ownCloud

 

8- Refresh your browser page 

DDKits ownCloud
DDKits ownCloud

**- To get access into your ownCloud Server /bin/bash:

ddkc-DOMAIN

 

**- Run the DDKits permissions fixer:

ddkc-DOMAIN-fix

 

**- (in case of any error in input, go to the DDKits installation folder and open ddkits-DOMAIN.html file   DDKits ownCloud this file will save all information been filled within the installation process with all important information)

DDKits ownCloud
DDKits ownCloud

Cloud home directory :
cloud-deploy/public
admin
