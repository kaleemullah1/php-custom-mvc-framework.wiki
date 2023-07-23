# Directory Structure

**Bootstrap**

This folder contains the files which are used to bootstrap the application and important components

**Classes**

This folder contains all the custom classes or libraries you want to write

**Configs**

This folder contains the config files

**Controllers**

This folder contains all controllers of the framework

**Database**

This folder is for migration or seed files of the application

**Middlewares**

This folder contains the middleware which can be used in routing and the request goes to middleware first before passing to controllers

**Model**

This folder contains all the database models of the application

**Providers**

This folder contains service providers which are part of the bootstrapping of the application. i.e. Route and View service providers

**public**

This folder contains public assets like Javascript, CSS, and Images

**Routes**

This folder contains the routing for the application

**View**

This folder contains all the views of the application

**index.php**

This file is called first of all when a request enters the application

# Routing
Routes can be defined in the routes.php file within the Routes directory

**Examples**

`Route::add(RequestMethod, route, Controller, ControllerMethod);`


`Route::add('GET', '/home', 'HomeController', 'home');`

`Route::add('POST', '/admin/login', 'Admin\AdminController', 'login');`

Now the home page route in a browser can be accessed like `http://base_url/home`

**NOTE :**  ` You need to add AllowOverride All in Apache's virtual Host file. Otherwise, you have to access your route like`

`http://base_url/index.php/home`

Routes can also be defined in groups using the prefix with the help of Closure functions

`Route::prefix('admin')->group(function ($route) {`

`        $route->add('POST', '/login', 'Admin\AdminController', 'login');`

`        $route->add('GET', '/profile', 'Admin\AdminController', 'profile');`

`});`

Now admin routes within the group can be accessed like

`http://base_url/index.php/admin/profile` or `http://base_url/admin/profile`

Same like that middleware can be assigned to routes

`Route::middleware(['web'])->prefix('admin')->group(function ($route){}`

Now Request will be passed to Middleware before being passed to the controller for all the routes that will be in the group.


# Request

With the help of the Request class all post and get parameters can be accessed easily

Include Request class `use App\Classes\Request;` And Request will be accessible as below

`$post = Request::$post` // It will return an array of post request parameters

`$post = Request::$get` // It will return an array of the get request parameters

If not sure of the request type simply call `$request = Request::$request`

Also, request params could be accessed with get() method

`$name = Request::get('name');`

$_SERVER array properties can be accessed like

`Request::getServerProp('DOCUMENT_ROOT');

Headers can be accessed like

`Request::getHeader('Authentication');`

 # Response

With the help of the Response class, it is easy to return responses in different formats

Include Response class `use App\Classes\Response;`

View file can be returned with help of the Response class as follow

`return Response::view('home');`

If any data needs to pass to the view pass array of data as second parameter to view() method

`return Response::view('home',array('key' => 'value'));`

And you can access $key in view file