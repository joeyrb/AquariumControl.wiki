# Setting up AquariumControl (Conch)
In order to run everything in the Web folder, the LAMP stack must first be installed.
LAMP stack stands for Linux, Apache, MySQL, and PHP. These three technologies used
together create the server that the system runs on. This guide assumes that Linux
is already installed on the machine being used to install the server. 

## INSTALL LAMP STACK

This section of the README uses the documentation from Ubuntu to show the commands
in the terminal needed to install the required components of the server.

The tutorial can be found [here](http://howtoubuntu.org/how-to-install-lamp-on-ubuntu "Ubuntu LAMP Install")

1. **Install Apache**

To install Apache you must install the Metapackage apache2. This can be done by searching for and installing in the Software Centre, or by running the following command.

`$ sudo apt-get install apache2`

2. **Install MySQL**

To install MySQL you must install the Metapackage mysql-server. This can be done by searching for and installing in the Software Centre, or by running the following command.

`$ sudo apt-get install mysql-server`

3. **Install PHP**

To install PHP you must install the Metapackages php5 and libapache2-mod-php5. This can be done by searching for and installing in the Software Centre, or by running the following command.

`$ sudo apt-get install php5 libapache2-mod-php5`

## Setup Server
Now that the LAMP stack is installed (our sever), the server needs to be setup.

1. **Restart Server**

Your server should restart Apache automatically after the installation of both MySQL and PHP. If it doesn't, execute this command.

`$ sudo /etc/init.d/apache2 restart`

2. **Check Apache**

Open a web browser and navigate to http://localhost/. You should see a message saying It works!

3. **Check PHP**
You can check your PHP by executing any PHP file from within /var/www/. Alternatively you can execute the following command, which will make PHP run the code without the need for creating a file .

`$ php -r 'echo "\n\nYour PHP installation is working fine.\n\n\n";'`


***

#### If everything went smoothly (lucky you), you should now have your LAMP stack installed and your server is ready to use!

***

# INSTALL NODEJS
For seamless interaction between the Raspberry Pi (**RPi**) and the clients, we must install nodejs to create a seamless connection between the two. 

I would like to thank Simon W. Jackson for providing an extremely simple tutorial on how to properly install this on the Raspberry Pi Zero (the one used for this project). His tutorial can be found [here](https://blog.miniarray.com/installing-node-js-on-a-raspberry-pi-zero-21a1522db2bb "NodeJS RPiZero Install").

1. **Download ARMv6l Version**

This version is slightly older than the ARMv7 version but it works with the RPi Zero.
```
$ cd ~
$ wget http://nodejs.org/dist/v4.2.4/node-v4.2.4-linux-armv6l.tar.gz
```

2. **Extract to Local Directory**

```
$ cd /usr/local
$ sudo tar xzvf ~/node-v4.2.4-linux-armv6l.tar.gz --strip=1
```

3. **Remove Debian's NodeJS Package**

You may not have it installed but should still try removing them to prevent future problems.

`$ sudo apt-get remove --purge npm node nodejs`

4. **Verify Installation**

Now check to make sure that the installation was successful by checking the version info with this command.

```
$ node -v
v4.2.4
```

5. **Increase Install Speed**

The default installer for nodejs is slow. This command will upgrade the installer and increase install speeds which will make development easier.

`$ sudo npm install -g npm`

This command may seem like it isn't working initially, but give it a little time to work.

**UPDATE**

Seems like there are some troubles with this method when using npm to install modules. The solution used for this project can be found [here](http://eddielee.me/running-node-js-on-a-raspberry-pi-zero/);