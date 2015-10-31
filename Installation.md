#Requirements

A Defyndian system requires a MySql database and RabbitMQ broker. These are available in standard repos on most Linux distros; using CentOS MariaDB and RabbitMQ packages are available (have to install epel-release).

##Database

Having installed a MySQL database, do basic setup (mysql_secure_installation, firewalls etc.) then import  the db.dump by doing the following:

    $ mysql -u root -p < db.dump
    $ mysql -u root -p
    mysql> FLUSH PRIVILEGES

It is required to log into the database once using the root account and FLUSH PRIVILEGES to allow the homeauto user which is used by all nodes (hoping to address this in future)


##RabbitMQ

The broker should simply need starting, all exchanges/queues are declared within the nodes. It is probably worth installing the management plugin however:

    $ rabbitmq-plugins enable rabbitmq_management

The management web page is then accessible at localhost:15672 (55762 on old versions)

##Building Source

The Defyndian system is build using [Gradle](http://gradle.org/gradle-download/), so setup should be straightforward, the quickest way is:

    gradle install

This will install the Defyndian-Core library to a repository on your local machine which will then be retrieved by defyndian modules on building.