The Ruby **Wamp::Worker** provides a way to integrate WAMP into larger 
applications including Ruby on Rails.

This GEM uses the following other libraries

 - [wamp_client](https://github.com/ericchapman/ruby_wamp_client)
   to connect to a WAMP router
 - [redis](https://github.com/redis/redis-rb)
   to handle messages between the different applications
 - [sidekiq](https://github.com/mperham/sidekiq)
   optionally to push registrations and subscriptions to the background

For more information, please see the following chapters.

 - [Runner](https://github.com/ericchapman/ruby_wamp_worker/wiki/Runner) - encapsulates running the worker(s)
 - [Configuration](https://github.com/ericchapman/ruby_wamp_worker/wiki/Configuration) - supports configuring the worker(s)
 - [Handlers](https://github.com/ericchapman/ruby_wamp_worker/wiki/Handlers) - provides implementing registrations and subscriptions
 - [Proxy](https://github.com/ericchapman/ruby_wamp_worker/wiki/Proxy) - abstracts the Redis communication

## Quick Start

``` ruby
require "wamp/worker"

class MyHandler
  include Wamp::Worker::Handler

  register "com.example.add", :add
  register "com.example.subtract", :subtract
  subscribe "com.example.listener", :listener

  def add
    args[0] + args[1]
  end
  
  def subtract
    args[0] - args[1]
  end
  
  def listener
    # Do something
  end
end

Wamp::Worker.log_level = :debug

Wamp::Worker.configure do
  connection uri: 'ws://127.0.0.1:8080/ws', realm: 'realm1'
end

Wamp::Worker.run
```