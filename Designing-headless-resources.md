Sometimes, you need to implement an API resource that is not tied to a particular data model in your
application. This might be because the resource is actually related to several different data models
at the same time, or because it's specific to your API. We call these _headless resources_ and they
are pretty simple to implement actually.

Let's take the example of an API for requesting data exports. In our example, the user will `POST`
a request to `/api/v1/data-exports` with a range of dates, and we will enqueue a background job to
send them the data for the requested dates.

We will set up our resource as usual (you can use the generator, if available, or do this manually
as instructed below), except for the following:

- we will only have a `Create` operation, contract and policy;
- we will not have a real model.

Instead of a DB-backed model, we will create one ourselves as a simple struct:

```ruby
# app/resources/api/v1/data_export/model.rb
module API
  module V1
    module DataExport
      Model = Struct.new(:from, :to)
    end
  end
end
```

Here are the instance decorator, `Create` contract and policy, in case you need them (note that we
don't need a collection decorator since we only have a `Create` operation):

```ruby
# app/resources/api/v1/data_export/policy.rb
module API
  module V1
    module DataExport
      class Policy < Pragma::Policy::Base
        def create?
          true
        end
      end
    end
  end
end

# app/resources/api/v1/data_export/decorator/instance.rb
module API
  module V1
    module DataExport
      module Decorator
        class Instance < Pragma::Decorator::Base
          property :from
          property :to
        end
      end
    end
  end
end

# app/resources/api/v1/data_export/contract/create.rb
module API
  module V1
    module DataExport
      module Contract
        class Create < Pragma::Contract::Base
          property :from, type: params(:date)
          property :to, type: params(:date)

          validation do
            required(:from).filled
            required(:to).filled
          end
        end
      end
    end
  end
end
```

Finally, we'll need a `Create` operation to use our headless model:

```ruby
# app/resources/api/v1/data_export/operation/create.rb
module API
  module V1
    module DataExport
      module Operation
        class Create < Pragma::Operation::Create
          self['model.class'] = API::V1::DataExport::Model
        end
      end
    end
  end
end
```

This is not the end though! By default, the `Create` operation will attempt to call `#save` on our
model, which will fail since our model is headless. Instead, we said we want to _sync_ our contract
and model (i.e. write the contract's data to the model), then enqueue a background job for
delivering the data to the user, so we are going to replace the `contract.default.save` step of the
operation with our own logic:

```ruby
# app/resources/api/v1/data_export/operation/create.rb
module API
  module V1
    module DataExport
      module Operation
        class Create < Pragma::Operation::Create
          self['model.class'] = API::V1::DataExport::Model

          step Pragma::Macro::Contract::Persist(method: :sync), replace: 'contract.default.save'
          success :enqueue_delivery!, after: 'contract.default.sync'

          def enqueue_delivery!(model:, **)
            # Example:
            # DataExports::DeliverJob.perform_later(model.from, model.to)
          end
        end
      end
    end
  end
end
```

That's everything! This API resource will work exactly the same as a regular one, except for the
fact that the data model won't be saved to the DB and is instead just used as a "container" to
perform some piece of business logic.