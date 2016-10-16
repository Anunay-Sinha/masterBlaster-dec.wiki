Welcome to the masterBlaster-dec wiki!
Master Blaster is an implementation of Fantasy League. You can read more about it [here](https://github.com/agarwalparesh53/masterblaster)

DEC stands for Data Engine - Core, this module is responsible for collecting game information from third party resources and passing it on for our Fantasy League to consume

***

This document will list down the API documentation.
We do have [Swagger2](http://swagger.io/) integrated and same can be addressed at the following [location](http://localhost:9000/mb/dec/swagger-ui.html#)
*However we still don't have a hosted solution*
Uptill that point in time we are adding a small documentation here
***
#API's#

##Basic Information##

DEC is Spring boot project with Actuators
Management Port [9001](http://localhost:9001/manage) | /manage being the context path
Server Port 9000 | /mb/dec being the context part

##Base Controller##
As a part of basic test of our controllers we do expose an echo call over and above the actuators.
+ `GET` /mb/dec/base/echo 
Will generate the howdy message from the server

