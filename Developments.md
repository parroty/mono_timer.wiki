Some notes on development. 
# Index
##### Libraries
- [Sidekiq](#sidekiq)  
- [Pushover](#pushover)  
- [Coveralls](#coveralls)  
- [NewRelic](#newrelic)

##### Tips and Notes
- [Ruby on Rails](#ruby-on-rails)
- [JavaScript](#javascript)

# Content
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

Applying coveralls gem allows to post the coverage report on http://coveralls.io/. By default, some of the rails config files (initializer or routes) can cause the reduced coverage amount. They're difficult to test and don't have much logics, and it would be one option to use `add_filter` of `simplecov` gem to exclude them from the report.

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

<a name="newrelic"/>
## NewRelic
[NewRelic](https://newrelic.com/) provides nice interface to monitor performance metrics. Along with the production mode in new relic web-site, the developer mode provides handy SQL-query analysis at local development.

Some notes are,
- Installing `newrelic_rpm` gem provides the agent-capability to monitor performance.
    - https://github.com/newrelic/rpm
- Developer mode analysis doesn't require sign-up for new-relic. The required setting file `newrelic.yml` can be separately downloaded by the following `curl` command.
    - https://devcenter.heroku.com/articles/newrelic#ruby-installation-and-configuration

```
curl https://gist.githubusercontent.com/rwdaigle/2253296/raw/newrelic.yml > config/newrelic.yml
```

- By default, Rails asset-files (css, js, etc.) are being monitored and becomes noisy. Specifying `rules.ignore_url_regexes: ["^/assets"]` in the `newrelic.yml` removes them.
   - https://discuss.newrelic.com/t/why-logged-assets-newrelic-request-in-developer-mode/4442/3
- There're some nice documents in the official site.
   - https://docs.newrelic.com/docs/agents/ruby-agent/installation-configuration/ruby-agent-installation
   - https://docs.newrelic.com/docs/agents/ruby-agent/developer-mode/developer-mode

<a name="ruby-on-rails"/>
## Ruby on Rails
### Retaining parameters configured in initializers
The `config\initializer` is useful for configuring parameters for the libraries. However, by default, these parameters are lost when reloading the page during the development. It's caused by auto-reload of rails doesn't invoke the initializer. Putting the initialization block into `Rails.application.config.to_prepare` allows to ensure to reload the setting during development.

```ruby
Rails.application.config.to_prepare do
  Notifier::Pushover.configure do |config|
    config.user  = ENV['PUSHOVER_USER_KEY']
    config.token = ENV['PUSHOVER_API_KEY']
  end
end
```

- Reference
    - http://guides.rubyonrails.org/configuring.html#initialization-events
    - http://stackoverflow.com/questions/8895103/how-can-i-keep-my-initializer-configuration-from-being-lost-in-development-mode

<a name="javascript"/>
## JavaScript
### Browser Tab Focus
`setInterval` function of JavaScript can be used for ticking the timer-clock, but the timer suspends on certain occasions like the browser tab goes into background or suspended which causes the incorrect display of timer. `window.document.hasFocus` can be used for checking the browser-focus state. The [timer.coffee](https://github.com/parroty/mono_timer/blob/master/app/assets/javascripts/timer.coffee) is using the value to identify the timing for resynchronizing the timer value with the server.

- Reference
    - http://stackoverflow.com/questions/4656387/how-to-detect-in-ios-webapp-when-switching-back-to-safari-from-background
    - http://stackoverflow.com/questions/8235139/how-can-it-be-detected-if-a-page-is-on-background-or-foreground-with-jquery-java