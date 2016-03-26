* Pre-configured modes of operation are:  
    * development  
    * test  
    * production  
* Defined in: **config/environments**  
* Default mode is **development**  
* Can be controlled by these environment variables: RAILS_ENV or RACK_ENV  


Bundler can be configured with different gem dependencies depending on the environment, e.g. the Gemfile can contain:  
      ```group :development do    
         gem 'pry-rails'    
      end```

`group :development, :test, :production do  `
  `gem 'nokogiri'  `
`end  `