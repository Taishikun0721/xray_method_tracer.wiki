## Pure Ruby
### Trace a Class

``` ruby
require "aws-xray-sdk"
require "xray_method_tracer"

class Main
  def hello_world
    "hello world"
  end
end

user_config = {
  sampling: true,
  name: "pure_ruby_app",
  daemon_address: "127.0.0.1:2000",
  context_missing: "LOG_ERROR",
  patch: %I[net_http aws_sdk]
}

XRay.recorder.configure(user_config)
XRayMethodTracer.new(klasses: [Main]).trace

puts Main.new.hello_world
```

### Tracing multiple classes
``` ruby
XRayMethodTracer.new(klasses: [Main, Main2, Main3]).trace
```


### Trace base class
``` ruby
XRayMethodTracer.new(base_klasses: [BaseService]).trace
```

Tracing a base class traces the methods of all classes that inherit from that base class

## Rails

### Setup aws-xray-sdk
To use `xray-method-tracer`, you need to setup [aws-xray-sdk](https://github.com/aws/aws-xray-sdk-ruby)

### Create a configuration file under `config/initializers`
``` ruby
# config/initializers/xray_method_tracer.rb
# frozen_string_literal: true

require 'xray_method_tracer'

Rails.application.config.after_initialize do
  Rails.application.eager_load!
  XRayMethodTracer.path_prefix = '/app'
  XRayMethodTracer.new(base_klasses: [ApplicationController, ApplicationRecord, ApplicationMailer]).trace unless Rails.env.test?
end

```

After initializing Rails, the three base classes `ApplicatoinController`, `ApplicationRecord`, and `ApplicationMailer` are loaded
This means that all controller, model and mailer methods are traced by default


If you are using Docker or similar and have specified a specific branch name in `WORKDIR`, use `XRayMethodTracer.path_prefix = '/app'`!
By default, it traces methods under `app/models` and `app/controllers`, which is the standard Rails directory structure
