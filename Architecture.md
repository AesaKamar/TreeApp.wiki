Architecture
============

TreeApp utilizes a two tier design. The backend is a MVC web api built using Sails.  
The frontend follows the MVVM pattern and is built using Angular and d3.

Backend
-------

The backend exposes a web api. When HTTP requests are sent to the api they are  
directed to the appropriate controller by routes.js. The controller performs the  
requested actions by calling upon services that modify the models. Models are connected  
to PostgreSQL through an Object Relational Mapping (ORM) framework called Waterline. 

####Backend Diagram
![diagram](http://i.imgur.com/OE6P7Mq.jpg)

Front-end
--------

