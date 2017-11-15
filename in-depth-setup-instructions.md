There are two ways to setup your development environment on a Mac:

1. This project is compatible with XAMPP an all-in-one apache+mysql-compatible database+php, which you can run locally.  However, this codebase will only work with XAMPP for PHP version 5.6, so please make sure you download and install that version.

See the installation instructions for
[OSX](https://www.apachefriends.org/faq_osx.html),
[Linux](https://www.apachefriends.org/faq_linux.html) or [Windows](https://www.apachefriends.org/faq_windows.html).  If you have XAMPP set up and working, you can skip to the steps under 'Clone Source Code' below.

#### To setup it up manually on OSX, here are step-by-step instructions:

- Install php (this section NOT needed for El Capitan)
  - `brew tap homebrew/dupes`
  - `brew tap homebrew/homebrew-php`
  - `brew install php56`

- enable php and mysql
  - `sudo apachectl start`
  - Open http://localhost/ in a browser. If page doesn't say "It works!", see below
  - `cd /Library/Webserver/Documents`
  - In a text editor, create ./index.php with these contents: `<?php phpinfo(); ?>` 
  - and in /etc/apache2/httpd.conf:
    - this line must be uncommented: `LoadModule php5_module libexec/apache2/libphp5.so`
  - finally, run `sudo apachectl restart`
  - verify php activation by visiting http://localhost/index.php (you should see a PHP configuration listing)


- Clone source code (XAMPP users start here)
  - `cd /Library/Webserver/Documents`
  - `sudo chmod a+w .`
  - `git clone https://github.com/ShiftGithub/shiftcal.git`
  - you should now be able to load http://localhost/shiftcal/www and see the calendar (no working back-end, and no events in it yet, though)

- Install and adjust MySQL database
  - Download version 5.6: https://dev.mysql.com/downloads/mysql/5.6.html#downloads - choose the 'dmg' version.  Note that you are not required to sign up for an Oracle account - there is a download link at the bottom of the page that asks you to sign up.
  - double-click the DMG file to open it, click the package icon to install
  - In Mac System Preferences, start MySQL server by double clicking on its icon in the bottom row
  - make the directory where PHP's mysql module expects to find a connector to the DB: `sudo mkdir /var/mysql`
  - link the DB connector socket into that location: `sudo ln -s /tmp/mysql.sock /var/mysql`
  - connect to mysql and create a password for root:  `/usr/local/mysql/bin/mysqladmin -u root password YOUR_TOP_SECRET_PASSWORD` # replace that last thing with a password of your choosing :)

- modify configuration to match your setup
  - `cd /Library/Webserver/Documents/shiftcal/`
  - `mkdir calendarimages` # where event images will be stored
  - `cp config.php.example config.php`
  - edit config.php to include appropriate paths, accounts/passwords, etc.  Change at least:
     - `$DBPASS` # should match what you set in the last section
     - set `$PATH` to `/shiftcal/www/index.html`
     - set `$IMAGEDIR` = "/Library/Webserver/Documents/shiftcal/calendarimages"
     - set `$IMAGEPATH` = "/shiftcal/eventimages"
 
- Create your MySQL database
  - download current schema from http://www.shift2bikes.org/shift_schema.mysql and save in a file of the same name
  - `/usr/local/mysql/bin/mysql -uroot -p < shift_schema.sql` # this assumes you've saved the default "shift" database name in config.php.  If not, adjust lines 18/19 before running.

You've now got a WORKING empty calendar.