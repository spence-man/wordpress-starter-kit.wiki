**PHP Unit**
```
wget https://phar.phpunit.de/phpunit-7.5.phar
chmod +x phpunit-7.5.phar
sudo mv phpunit-7.5.phar /usr/local/bin/phpunit
phpunit --version
```
[wordpress phpunit](https://make.wordpress.org/core/handbook/testing/automated-testing/phpunit/)

**WP-CLI**

```
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
chmod +x wp-cli.phar
sudo mv wp-cli.phar /usr/local/bin/wp 
```

**Brew & MySQL**
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install mysql
```

**CodeSniffer**
```
composer global require "squizlabs/php_codesniffer=*"
```