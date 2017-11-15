#### This project is compatible with XAMPP an all-in-one apache+mysql-compatible database+php, which you can run locally.  

**Warning:  this codebase will only work with XAMPP for PHP version 5.6, so please download that version from their downloads page.**

See the installation instructions for
[OSX](https://www.apachefriends.org/faq_osx.html),
[Linux](https://www.apachefriends.org/faq_linux.html) or [Windows](https://www.apachefriends.org/faq_windows.html).  If you have XAMPP set up and working, you can skip to the steps under 'Clone Source Code' below.

#### To setup it up manually on OSX, here are step-by-step instructions:

- Install php (this section NOT needed for El Capitan)
  - `brew tap homebrew/dupes`
  - `brew tap homebrew/homebrew-php`
  - `brew install php56`

- enable php and mysql (this section needed by everyone)
  - `sudo apachectl start`
  - Open http://localhost/ in a browser. If page doesn't say "It works!", see below
  - `cd /Library/Webserver/Documents`
  - In a text editor, create ./index.php with these contents: `<?php phpinfo(); ?>` 
  - and in /etc/apache2/httpd.conf:
    - this line must be uncommented: `LoadModule php5_module libexec/apache2/libphp5.so`
  - finally, run `sudo apachectl restart`
  - verify php activation by visiting http://localhost/index.php (you should see a PHP configuration listing)

- Clone source code
  - `cd /Library/Webserver/Documents`
  - `sudo chmod a+w .`
  - `git clone https://github.com/ShiftGithub/shiftcal.git`
  - you should now be able to load http://localhost/shiftcal/www and see the calendar (no events in it, though)

- Install and adjust MySQL database
  - Download version 5.6: https://dev.mysql.com/downloads/mysql/5.6.html#downloads - choose the 'dmg' version.  Note that you are not required to sign up for an Oracle account - there is a download link at the bottom of the page that asks you to sign up.
  - double-click the DMG file to open it, click the package icon to install
  - In Mac System Preferences, start MySQL server by double clicking on its icon in the bottom row
  - make the directory where PHP's mysql module expects to find a connector to the DB: `sudo mkdir /var/mysql`
  - link the DB connector socket into that location: `sudo ln -s /tmp/mysql.sock /var/mysql`

- Untar includes.tgz
  - `cd /Library/Webserver/Documents`
  - `sudo tar xzf shiftcal/includes.tgz`

- Create an empty MySQL database
  - `/usr/local/mysql/bin/mysql -uroot < init.sql`