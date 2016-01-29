##Design
In progress

##Components

* [.NET 4.5.2](https://www.microsoft.com/net) - the frameworks used.
* [Visual Studio 2015 Community Edition](https://www.visualstudio.com) - a integrated development enviroment.
* [Visual Studio Code](https://code.visualstudio.com/) - a programmer's editor. 
* [Ninject](http://www.ninject.org/) - dependency injection container to load the web services and depedencies.
* [Log4Net](https://logging.apache.org/log4net/) - for logging services.
* [Xunit](http://xunit.github.io/) - for unit testing.
* [Nuget](http://nuget.org/) - for package management.
* [Node](https://nodejs.org/) / [NPM](https://www.npmjs.com/) / [Gulp](http://gulpjs.com/) - for building the application.
* [NancyFx](http://nancyfx.org/) - a lightweight, low-ceremony, framework for building HTTP based services.
* [Topshelf](http://topshelf-project.com/) - a library to faciliate the implementation of a windows service.
* [Fluent Validation](https://github.com/JeremySkinner/FluentValidation) - A small validation library.

##Solution

###Projects
* `service` - is a windows service and command line application.  

* `common` - common classes 

* `common.tests` -  unit tests for the common project

* `service.health` - a 'heart beat' service

* `service.health.tests` - a 'heart beat' service
