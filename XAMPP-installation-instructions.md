
**Note that this codebase will only work with XAMPP for PHP version 5.6, so please make sure you download and install that version.**

### already have XAMPP?
If you already have XAMPP set up and working, you can check your configuration differences with the [configuration changes section](#changes) below so you can adjust the paths in the rest of the setup instructions to match your setup, and then [rejoin the main tutorial to check out the code and get it setup](https://github.com/Shift2Bikes/shiftcal/wiki/in-depth-setup-instructions#xampp).

### need to install XAMPP?
If you don't have XAMPP and want to get it, see the installation instructions for:
- [OSX](https://www.apachefriends.org/faq_osx.html)
- [Linux](https://www.apachefriends.org/faq_linux.html) or 
- [Windows](https://www.apachefriends.org/faq_windows.html)

**Don't forget - download the php 5.6 version!**

### setup

- Start up apache and mysql.  That's all that's required, but reading the rest of this page will it easier to follow the main installation instructions.

### optional - match the main instructions' settings.
  
- You could reconfigure your Apache settings to match what's in the main guide:
```
DocumentRoot "/Library/Webserver/Documents"
<Directory "/Library/Webserver/Documents">
```
> _(there may be more than one instance of those two lines.  But, you only need to edit the ones that are right next to each other and had some other value like `/Applications/XAMPP/xamppfiles/htdocs` before)_

- You'll also want to use a different path to 'mysql' - `/Applications/XAMPP/bin/mysql`

- now that you know that, [rejoin the main installation instructions](https://github.com/Shift2Bikes/shiftcal/wiki/in-depth-setup-instructions#xampp)