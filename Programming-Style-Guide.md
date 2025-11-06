We will use Laravel Pint for code formatting.

https://laravel.com/docs/12.x/pint

To properly integrate Pint with VSCode, each developer should install [Laravel Pint's extension](https://marketplace.visualstudio.com/items?itemName=open-southeners.laravel-pint) (unofficial but works).

Then, add this to VSCode settings to enable applying Laravel Pint styles on file save:
```json
"[php]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "open-southeners.laravel-pint"
}
```

We created a custom command to run Pint with a prettier syntax. You should run it after doing some changes, specially before making any commit
```bash
php artisan pint
```

This will check and modify all projects' files according to the defined rules on `pint.json`
