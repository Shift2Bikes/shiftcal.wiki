#### This project is compatible with XAMPP an all-in-one apache+mysql-compatible database+php, which you can run locally.  

**Warning:  this codebase will NOT work with XAMPP if they upgrade beyond php 5.6, so check the version included on the landing pages.**

See the installation instructions for
[OSX](https://www.apachefriends.org/faq_osx.html),
[Linux](https://www.apachefriends.org/faq_linux.html) or [Windows](https://www.apachefriends.org/faq_windows.html).  If you have XAMPP set up and working, you can skip to the steps under 'Clone Source Code' below.

#### To setup it up manually on OSX, here are step-by-step instructions:

- Install php
  - `brew tap homebrew/dupes`
  - `brew tap homebrew/homebrew-php`
  - `brew install php56`

- enable php and mysql
  - `sudo apachectl start`
  - Open http://localhost/ in a browser. If page doesn't say "It works!", see below
  - `cd /Library/Webserver/Documents`
  - In text editor, make sure index.php says: `<?php phpinfo(); ?>` 
  - and in /etc/apache2/httpd.conf, this line must not be commented out: `LoadModule php5_module libexec/apache2/libphp5.so`
  - `sudo apachectl restart`

- Clone source code
  - `cd /Library/Webserver/Documents`
  - `git clone https://github.com/ShiftGithub/shiftcal.git`

- Install and adjust MySQL database
  - Download and install mysql-5.6.26-osx10.9-x86_64.tar.gz (or other mysql-5.6 osx-64bit-specific tarball)
  - In Mac System Preferences, create an instance of MySQL server by double clicking on icon
  - make the directory where PHP's mysql module expects to find a connector to the DB: `sudo mkdir /var/mysql`
  - link the DB connector socket into that location: `sudo ln -s /tmp/mysql.sock /var/mysql`

- Untar includes.tgz
  - `cd /Library/Webserver/Documents`
  - `sudo tar xzf shiftcal/includes.tgz`

- Create an empty MySQL database
  - `/usr/local/mysql/bin/mysql -uroot < init.sql`