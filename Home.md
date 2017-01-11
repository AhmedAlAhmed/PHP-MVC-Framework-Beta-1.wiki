## Welcome to the PHP-MVC-Framework-Beta-1

### How to use PHP-MVC-Framework-Beta-1 with your project ? 
1. Clone the project .
2. Put your routes into load_framework.php file.
3. Write your controllers as you want .
4. Design your view files and merge codes .


`<?php 

include_once './config/Route.php';
$route = new Route();

$route->get("search/?/?", "HomeController@Search");

$route->get("/", "HomeController@index");

$route->get("mobiles/list/", "HomeController@list_of_mobile");




$route->start();

?>`


