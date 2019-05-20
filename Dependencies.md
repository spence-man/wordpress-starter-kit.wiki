**PHP Unit**
```
php -v
cd ~
composer global require phpunit/phpunit ^7
phpunit -h
```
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