**Database**
```
# Backup Database
wp db export wp-$(date +"%Y%m%d_%H%M%S").sql
# Export MySQL dump
mysqldump -uroot wordpress_dev > dump.sql
# Import MySQL dump
mysql -uroot wordpress_test < dump.sql
# Path to Mamp MySQL
/Applications/MAMP/Library/bin/mysql -uroot -proot

# Creating a Database
CREATE DATABASE wordpress_dev_tests;
GRANT ALL PRIVILEGES ON wordpress_dev_tests.* TO "root"@"localhost" IDENTIFIED BY "";
FLUSH PRIVILEGES;
EXIT;
```
**Changing Codesniffer defaults**
```
phpcs --config-set default_standard PSR2
phpcs --config-set installed_paths ~/.composer/vendor/squizlabs/php_codesniffer/src/Standards/PSR2/ruleset.xml
phpcs --config-set show_progress 1
phpcs --config-set colors 1
phpcs --config-set show_warnings 0
phpcs --config-set tab_width 4
phpcs --config-show
// ignore vendor directory & run all current dir files
phpcs --ignore=vendor .
// Show sniff codes in all reports
phpcs -s [filename].php
```

**Editing Xdebug in Mamp**

Copy this and paste in both MAMP ini files (don't ask me why there's two)
```
[xdebug]
zend_extension="/Applications/MAMP/bin/php/php7.2.7/lib/php/extensions/no-debug-non-zts-20100525/xdebug.so"
xdebug.remote_autostart=1
xdebug.remote_enable=1
xdebug.remote_host=localhost
xdebug.remote_port=9000
xdebug.remote_handler=dbgp
```

_Replace php7.2.7 with your version (if different)_
```
php -v
open /Applications/MAMP/bin/php/php7.2.7/conf/php.ini -a Sublime\ Text
open /Applications/MAMP/conf/php7.2.7/php.ini -a Sublime\ Text
```