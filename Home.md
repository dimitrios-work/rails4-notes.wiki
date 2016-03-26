Welcome to the rails4-notes wiki!

+ create new rails project: **rails new _project-name_**
* Files/Folders located inside a project folder and purpose  
    * **app/** 	Contains the controllers, models, views, helpers, mailers and assets for your application.   
    * **bin/** 	Contains the rails script that starts your app and can contain other scripts you use to setup, deploy or run your application.  
    * **config/** 	Configure your application's routes, database, and more.  
    * **config.ru** 	Rack configuration for Rack based servers used to start the application.  
    * **db/** 	Contains your current database schema, as well as the database migrations.  
    * **Gemfile** 	Used by the Bundler gem.  
    * **Gemfile.lock** 	Used by the Bundler gem. **(don't gitignore this file!)**   
    * **lib/** 	Extended modules for your application.  
    * **log/** 	Application log files.  
    * **public/** 	The only folder seen by the world as-is. Contains static files and compiled assets.  
    * **Rakefile** 	This file locates and loads tasks that can be run from the command line. The task definitions are defined throughout the components of Rails. Rather than changing Rakefile, you should add your own tasks by adding files to the lib/tasks directory of your application.  
    * **README.rdoc** 	This is a brief instruction manual for your application. You should edit this file to tell others what your application does, how to set it up, and so on.  
    * **test/** 	Unit tests, fixtures, and other test apparatus. These are covered in Testing Rails Applications.
    * **tmp/** 	Temporary files (like cache, pid, and session files).  
    * **vendor/** 	A place for all third-party code. In a typical Rails application this includes vendored gems. You can also package all your gems in here (for distribution along with your app for example), using **bundle package** and deploy using **bundle install --local**, this way you can bundle gems not available in rubygems for example.  
* How to start your rails server: **_project-name_/bin/rails server** (will start in [development mode](https://github.com/dimitrios-work/rails4-notes/wiki/Modes-of-operation) by default)






