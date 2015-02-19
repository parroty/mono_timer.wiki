Some notes on development. 
##### Table of Contents  
[Sidekiq](#sidekiq)  
[Pushover](#pushover)  
[Coveralls](#coveralls)  

<a name="headers"/>
## Sidekiq
https://github.com/mperham/sidekiq

Using Sidekiq for triggering timer-notification as background process.

### Deploying Sidekiq on Heroku
#### Dyno Configuration
Sidekiq requires background process in addition to Rails web process itself by default, and it leads to additional dyno costs on Heroku. The Unicorn feature to spawn sidekiq process inside web process can reduce the number of dynos.

At `Procfile`,

```
web: bundle exec unicorn -p $PORT -E $RACK_ENV -c ./config/unicorn.rb
```

At `config/unicorn.rb`,
```ruby
before_fork do |server, worker|
   @sidekiq_pid ||= spawn("bundle exec sidekiq -c 2")
end
```

- Reference
    - https://coderwall.com/p/fprnhg/free-background-jobs-on-heroku

#### Redis Configuration (Configuration Setting)
Sidekiq requires redis, and it works with [Redis To Go](https://addons.heroku.com/redistogo) on Heroku environment. 
For connecting to redis, REDIS_URL configuration variable on Heroku needs to be set through GUI console or `heroku config:set` CLI command.

```
REDIS_URL=redis://redistogo:xxxxxx@yyyyy.redistogo.com:10588/
```

The official wiki notes the variable name as `REDIS_PROVIDER`, but `REDIS_URL` worked for me.

- Reference
    - https://github.com/mperham/sidekiq/wiki/Deployment
    - https://github.com/mperham/sidekiq/issues/1720


#### Redis Configuration (Connection Limit)
The free tier of Redis To Go has limited number of connections and can cause `Error fetching message: ERR max number of clients reached` errors.

Limiting the number of connections with `config/initializers/sidekiq.rb` setting removed the error.
```ruby
require 'sidekiq'

Sidekiq.configure_client do |config|
  config.redis = { :size => 1 }
end

Sidekiq.configure_server do |config|
  config.redis = { :size => 2 }
end
```

- Reference
    - http://manuel.manuelles.nl/blog/2012/11/13/sidekiq-on-heroku-with-redistogo-nano/

<a name="pushover"/>
## Pushover
https://pushover.net/

Using Pushover for sending notification across multiple devices (Mac, iPhone, Android).

#### TBD

<a name="coveralls"/>
## Coveralls 
https://rubygems.org/gems/coveralls
https://rubygems.org/gems/simplecov

Applying coveralls gem allows to post the coverage report on http://coveralls.io/. By default, some of the rails config files (initializer or routes) can cause the reduced coverage amount. They're difficult to test and doesn't have much logics, and it would be one option to use `add_filter` of `simplecov` gem to exclude some of them from the report.

```ruby
require "coveralls"
Coveralls.wear!

SimpleCov.formatter = SimpleCov::Formatter::MultiFormatter[
  SimpleCov::Formatter::HTMLFormatter,
  Coveralls::SimpleCov::Formatter
]
SimpleCov.start do
  add_filter "config"
end
```

- Reference
    - https://github.com/colszowka/simplecov#string-filter
    - http://stackoverflow.com/questions/18114126/is-there-a-way-to-exempt-files-folders-from-coveralls-test-coverage-scoring