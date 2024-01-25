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
XRayMethodTracer.trace(klasses: [Main])

puts Main.new.hello_world
```

### Tracing multiple classes
``` ruby
XRayMethodTracer.trace(klasses: [Main, Main2, Main3])
```


### Trace base class
``` ruby
XRayMethodTracer.trace(base_klasses: [BaseService])
```

Tracing a base class traces the methods of all classes that inherit from that base class

## Rails

### Create a configuration file under `config/initializers`
``` ruby
# config/initializers/xray_method_tracer.rb
require 'xray_method_tracer'

Rails.application.config.after_initialize do
  Rails.application.eager_load!

  base_klasses = [BaseService, BaseUsecase]
  klasses = [Human, Bird, Fish]
  XRayMethodTracer.trace(base_klasses, klasses)
  end
end
```

After initializing Rails, the three base classes `ApplicatoinController`, `ApplicationRecord`, and `ApplicationMailer` are loaded
This means that all controller, model and mailer methods are traced by default
