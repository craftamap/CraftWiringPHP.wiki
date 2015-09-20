This is a tutorial setting up an Raspberry Pi Model B for CraftWiringPHP running Raspbian.

## Webserver
### Apache

First, install apache web server:

`sudo apt-get update`

`sudo apt-get install apache2`

You can now reach the server with your local ip.

But we also need PHP:

`sudo apt-get install php5`


The webserver is now ready for the use, but if you want to use it for private usage, MySQL, phpMyAdmin and an FTP-Server is also recommended. For this, follow this guide (comming soon).