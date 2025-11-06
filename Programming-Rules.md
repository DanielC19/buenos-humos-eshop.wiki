# General
- Use type hints for all method parameters and responses
- Use camelCase for variable names
- Use PascalCase for class names
- Use camelCase for method names
- Variable names should be descriptive of its content

# Controllers
- NEVER use `echo`, `print`, or `var_dump` in controllers
- NEVER perform direct database queries using DB facade. Use Eloquent models
- Validate all incoming requests using `validate()`, defining in the model a `rules()` method, NEVER on the controller
- Follow RESTful conventions when possible (index, show, create, store, edit, update, destroy)
- Keep business logic in services and utils
- Pass all needed variables to the view in an associative array `$viewData`

# Models
- Model names must be singular
- Table names must be plural and snake_case
- Foreign key columns must follow pattern: {model}_id
- Define a `rules()` static method to return the validation rules in an array
- Define setters and getters for all attributes
- Define fillable for mass asignment
- Define eloquent relationships in both directions
- Define casts for date, boolean, and JSON attributes
- Comment all attributes of the model with @property before the class definition
- Use soft deletes when data should be preserved
- Methods should be ordered like: setters/getters (each attribute together), helper methods, relationships

# Routes
- **API routes:** Place in routes/api.php (if needed expose with `php artisan install:api`)
- **Web routes:** Place in routes/web.php
- **Admin routes:** Create separate routes/admin.php
- All routes must be associated with a controller in this format: `[Controller::class, 'method']`
- NEVER define business logic in route, only controller and method association
- Group related routes using `Route::group()`
- All Web and Admin routes should be named with an alias

# Views
- All views must use Blade templating engine
- All views must extend a base layout
- NEVER perform database queries in views
- NEVER use PHP logic beyond simple conditionals and loops
- NEVER open @php or <?php tags in views
- Only access object's data from its getters
- Pass only IDs on route parameters, not the entire object
- Use LANG in all static texts