We will use Laravel Pint for code formatting.

To install pint we should run (it's already installed)
```bash
composer require laravel/pint --dev
```

To properly integrate Pint with VSCode, each developer should install [Laravel Pint's extension](https://marketplace.visualstudio.com/items?itemName=open-southeners.laravel-pint) (unofficial but works).

Then, add this to VSCode settings to enable applying Laravel Pint styles on file save:
```json
"[php]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "open-southeners.laravel-pint"
}
```

We created a custom command to run Pint with a prettier syntax. 
```bash
php artisan pint
```

This will check and modify all projects' files according to the defined rules on `pint.json`
