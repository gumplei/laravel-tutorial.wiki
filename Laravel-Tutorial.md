# Laravel Tutorial

## Software requirement
- PHP 5.6 or above
- [Composer](https://getcomposer.org/)
- node.js
- Text editor (Sublime, PHPStorm)

## Install Laravel
### Use composer to install 
Execute the following command to create laravel project.

`composer create-project --prefer-dist laravel/laravel [project-name]`

After create the project, go to your project folder and execute the following 

`cd project-name`

`npm install`

You can try to start the testing server with the following command

`php artisan serve`

and then you would open your browser to try http://localhost:8000

## Start to build an application
### Laravel project folder structure

- app: the folder to store our code.
- resource: to store html template, translation file and other resources file (e.g. jpeg file, css and javascript)
- config: configuration file for each application module or extension.
- database: database related files, such as the script for create database schema, script for populate the init data of application.
- routes: the application route configuration.
- test: testing script
- vendor: folder to store all extension
- .env: the value of the application variable.


### Define a route to show hello world
1. Edit the file routes/web.php
2. Add the following line
  ```
    Route::get('/hello', function() {
        echo('hello world');
    });
  ```

### Create the first view
1. Create a new file called hello-world.blade.php in resource/views.
2. copy the following content to that file
  ```
	<html>
		<body>
			Hello world!
		</body>
	</html>
  ```
3. update routes/web.php
  ```
    Route::get('/hello', function() {
        return view('hello-world');
    });
  ```
4. Press the parameter from the url to the view
  Update the resources/views/hello-world.blade.php
  ```
	<html>
		<body>
			Hello world! {{ $name }}
		</body>
	</html>
  ```

  Update the routes/web.php
  ```
    Route::get('/hello/{name?}', function ($name = null) {
        return view('hello-world', compact('name'));
    });
  ```

### Use Controller to handle the logic
1. Execute the following command to create the HelloWorldController

  'php artisan make:controller`

2. Edit the app/Http/Controllers/HelloWorldController.php

  ```
<?php

namespace App\Http\Controllers;

class HelloWorldController extends Controller
{
    public function sayHello($name = '')
    {
        return view('hello-world', compact('name'));
    }
}
```

3. Update the routes/web.php

  `Route::get('/hello/{name?}', 'HelloWorldController@sayHello');`


