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

**NOTE:**  ` You need to add AllowOverride All in Apache's virtual Host file. Otherwise, you have to access your route like`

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

# Controllers
Controllers could be defined in the Controllers directory

Namespaces are important for the controllers and the routes. Routes will try to find the Controller class in App\Controllers Namespace, Don't forget to use the correct namespaces

A controller can be created like `Class DashboardController extends Controller`

By extending Controller class $this->session and other default properties could be inherited easily. And more custom attributes and properties can be defined as well

# Views

A view is a simple PHP file in the Views directory and could be returned from the controller as follow

`return Response::view('home');`

If a view is created in another directory in the View directory it can simply be returned as follow

`return Response::view('admin/dashboard');`

# Request

With the help of the Request class all post and get parameters can be accessed easily

Include Request class `use App\Classes\Request;` And Request will be accessible as below

`$post = Request::$post` // It will return an array of post request parameters

`$post = Request::$get` // It will return an array of the get request parameters

If not sure of the request type simply call `$request = Request::$request`

Also, request params could be accessed with the get() method

`$name = Request::get('name');`

$_SERVER array properties can be accessed like

`Request::getServerProp('DOCUMENT_ROOT');

Headers can be accessed like

`Request::getHeader('Authentication');`

 # Response

With the help of the Response class, it is easy to return responses in different formats

Include Response class `use App\Classes\Response;`

View file can be returned with the help of the Response class as follow

`return Response::view('home');`

If any data needs to pass to the view pass array of data as the second parameter to the view() method

`return Response::view('home',array('key' => 'value'));`

And $key can be accessed in the view file

JSON response can also be returned with the response

`return Response::json($data);`

# Models

A model can be defined in the Models directory by extending App\Model class

It will inherit $this->connection property through which queries can be executed

# Middlewares

Middleware is used to authenticate or validate the request

A middleware can be created in the Middlewares directory by implementing the App\Middleware interface

The `handle()` function contains the middleware logic to validate or authenticate routes on the basis of the different needs of the application

Example WebMiddleware

`public function handle()`

`    {`

`        $session_manager = new SessionManager();`

`        $user = $session_manager->get('user');`

`        if(empty($user)){`

`            Response::redirect('login');`

`        }`

`    }`

If the route will be grouped with middleware, Request will first pass to the Middleware class and after validating logic it will be passed to the controller

# Configs

All config files are placed in the Configs directory

These files are auto-loaded by the framework.

For example, the framework contains a config.php file where configurations can be defined as follow

`$configs['database'] = array(
            'host' => '127.0.0.1',
            'user' => 'root',
            'password' => '',
            'database' => 'test'
        );`

and anywhere in the framework, these configs can be accessed with the `getConfigs()` method

