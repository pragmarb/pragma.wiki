Sometimes, you might need to detect whether a property has been changed in an `Update` operation, so
that you can run some piece of business logic. If you want to do it _after_ saving, you can usually
accomplish it with your ORM, so we're not going to explore that scenario. However, with contracts 
you can also detect when a property is being changed _before_ saving, by calling the `#changed?` 
method.

WIP: Need a good example.