# Wordpress Starter Kit

Simple setup for WordPress local development testing.

**Depedencies:** 
[Homebrew](https://docs.brew.sh/Installation), [PHPUnit](https://phpunit.de/getting-started/phpunit-8.html), [PHP Codesniffer](https://github.com/squizlabs/PHP_CodeSniffer), [WP CLI](https://wp-cli.org/#installing), [XDebug](https://xdebug.org/docs/install), [Visual Studio Code](https://code.visualstudio.com/)

[See Wiki](https://github.com/spence-man/wordpress-starter-kit/wiki/Dependencies) to install dependencies.

### Setup

**Install Starter Package & Setup WordPress**

```
git clone https://github.com/spence-man/wordpress-starter-kit
cd /wordpress-starter-kit
openssl rand -base64 12 >> dbpass.txt
wp config create --dbname=wordpress_dev --dbuser=wordpress_user --dbhost=localhost:8222 --prompt=dbpass < dbpass.txt
wp core install --url=http://localhost:8222/ --title=Wordpress-Dev --admin_user=wordpress-user --admin_password=password --admin_email=example@example.com

# Make Executable
chmod +x run.sh
# Run PHP Server
bash run.sh
```










#### Misc

Backup Database

`wp db export wp-$(date +"%Y%m%d_%H%M%S").sql`

#### Troubleshoot

- [wp cli error connection](http://laurenpittenger.com/wpcli-error-establishing-database-connection-mamp/)
