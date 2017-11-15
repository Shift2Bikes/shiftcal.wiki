## Overview

There are two ways to setup your development environment on a Mac.  

1. You can use the tools probably already installed on your Mac.  This is probably easiest for a modern mac but if one of the first commands you try fails (php or apachectl) then you should try #2 (XAMPP)
2. You can download XAMPP, a package that can make setup easier.  If you want to use XAMPP, use [the XAMPP-specific](https://github.com/Shift2Bikes/shiftcal/wiki/XAMPP-installation-instructions) instructions.  They'll link you back to this page when the setup processes converge :)

### To setup it up manually on OSX, here are step-by-step instructions:

#### Install php _(this section NOT needed for El Capitan)_
- [install homebrew if you need it](https://brew.sh), then
- `brew tap homebrew/dupes`
- `brew tap homebrew/homebrew-php`
- `brew install php56`

#### enable php
- `sudo apachectl start`
- Open http://localhost/ in a browser. If page doesn't say "It works!", stop here and seek help.
- `cd /Library/Webserver/Documents`
- In a text editor, create ./test.php with these contents: `<?php phpinfo(); ?>` 
- in /etc/apache2/httpd.conf:
  - uncomment `LoadModule php5_module libexec/apache2/libphp5.so`
- `sudo apachectl restart`
- verify php activation by visiting http://localhost/test.php (you should see a PHP configuration listing.  If you don't, stop here and seek help.)

#### Install and adjust MySQL database
- Download version 5.6: https://dev.mysql.com/downloads/mysql/5.6.html#downloads - choose the 'dmg' version.  _Note that you are not required to sign up for an Oracle account - there is a download link at the bottom of the page that asks you to sign up._
- double-click the DMG file to open it, click the package icon to install
- in System Preferences, start MySQL server by double clicking on its icon in the bottom row
- make the directory where PHP's mysql module expects to find a connector to the DB: `sudo mkdir /var/mysql`
- link the DB connector socket into that location: `sudo ln -s /tmp/mysql.sock /var/mysql`
- connect to mysql and create a password for root:  `/usr/local/mysql/bin/mysqladmin -u root password YOUR_TOP_SECRET_PASSWORD` # replace that last thing with a password of your choosing :)

#### Clone source code (XAMPP users start here<a name=xampp></a>)
- `cd /Library/Webserver/Documents` # _(XAMPP users use your own setting, maybe /Applications/XAMPP/xamppfiles/htdocs?)_
- `sudo chmod a+w .`
- `git clone https://github.com/Shift2Bikes/shiftcal.git`
- you should now be able to load http://localhost/shiftcal/www and see the calendar (no working back-end, and no events in it yet, though.  If you don't see that, stop here and seek help.)

#### modify code configuration to match your setup
- `cd /Library/Webserver/Documents/shiftcal/`
- `mkdir calendarimages` # where event images will be stored
- `cp config.php.example config.php`
- edit config.php to include appropriate paths, accounts/passwords, etc.  Change at least:
   - `$DBPASS` # should match what you set in the last section
   - set `$PATH` to `/shiftcal/www/index.html`
   - set `$IMAGEDIR` = "/Library/Webserver/Documents/shiftcal/calendarimages"
   - set `$IMAGEPATH` = "/shiftcal/eventimages"
 
#### Create your MySQL database
- download current schema from http://www.shift2bikes.org/shift_schema.mysql and save
- `/usr/local/mysql/bin/mysql -uroot -p < shift_schema.sql` # this assumes two things:
  - you've saved the default "shift" database name in config.php.  If not, adjust lines 18/19 before running.
  - you're using the system mysql install.  If not, use XAMPP's mysql, maybe /Applications/XAMPP/bin/mysql ?

Hopefully you've now got a WORKING empty calendar at http://localhost/shiftcal/www !  [Ping fool for help if not!](mailto:gently@gmail.com)