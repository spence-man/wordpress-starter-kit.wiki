# Calandra Financial Group
A WordPress theme used for local development.

## Installation
This a WordPress theme based off a single site installation using WP CLI. Ensure you have the [WordPress](https://wordpress.org/support/article/how-to-install-wordpress/) core and [WP CLI](https://wp-cli.org/) installed before following through this setup.

Once you have the core installation configured, setup this theme:

### Add calandra data
      # WordPress Core
      cd wordpress/
      wp site create --slug=calandra --title="Calandra Financial Group"
      cd wp-content/themes
      git clone https://github.com/[your-repo]/calandra.git calandra

### Activate Plugins
      wp plugin activate --url=localhost/calandra advanced-custom-fields-pro gravityforms

### Enable and Activate Theme
      wp theme activate calandra --url=localhost/calandra

### Enable pretty permalinks
      wp rewrite structure '/%postname%/' --url=localhost/calandra

### Installing Dependencies
- `$ cd wp-content/themes/calandra`
- `$ npm install --global gulp-cli` to install gulp if you have not done so already
- `$ npm install` to install everything else

### Update wp-config
- Add the Google API key to your `wp-config.php`:
```
define( 'CALANDRA_GOOGLE_MAPS_KEY', 'your_key_here' );
```

### Running
- `$ gulp styles` to process the css
- `$ gulp scripts` to process the scripts
- `$ gulp watch` to watch js and sass changes and reload them in the browser

### Surprises
Two paid plugins are used in this theme, [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/) and [Gravity Forms](https://www.gravityforms.com/). Enter license keys for full functionality and integration.
