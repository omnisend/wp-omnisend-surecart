# Omnisend for SureCart Add-On

WordPress add-on plugin that integrates SureCart with [Omnisend](https://www.omnisend.com/) so store contacts, orders, and product data can be synced for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-surecart-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [SureCart](https://wordpress.org/plugins/surecart/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-surecart/`: Distributable plugin source
  - `class-omnisend-surecartaddon.php`: Plugin header and bootstrap
  - `includes/`: Actions, converters, cron jobs, mappers, providers, services, and transformers
  - `assets/`: CSS, images, and JavaScript assets
  - `templates/`: Admin settings templates
  - `languages/`: Translation template (`.pot`)
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `.phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s --ignore=node_modules,build/\* omnisend-for-surecart
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf --ignore=node_modules,build/\* omnisend-for-surecart
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-surecart/readme.txt` for details.
