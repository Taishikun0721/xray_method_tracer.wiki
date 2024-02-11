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
