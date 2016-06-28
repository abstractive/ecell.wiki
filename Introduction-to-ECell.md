# WIP

ECell is a framework built on Celluloid and ØMQ for building concurrent, networked, service-based systems.

ECell systems are built out of services called **Pieces**, which occupy entire Ruby processes (a Piece works with process-global state; this may or may not be changed). Each Piece has one **Subject**, which is its "primary" actor. Subjects instantiate the class `Subject`, which includes a state machine governing the life cycle of the Piece. We define a type of Piece we can run by writing a subclass of `Subject`; such a subclass is called a **Sketch**. Here's a simple Sketch:

```ruby
require 'ecell/elements/subject'
require 'ecell/base/designs/follower'
require 'ecell/base/designs/answerer'

class Adder < ECell::Elements::Subject
  def initialize(configuration={})
    design! ECell::Base::Designs::Follower,
            ECell::Base::Designs::Answerer
    super(configuration)
  end

  module RPC
    def add(x, y)
      x + y
    end
  end
  include RPC
end
```

This Piece makes use of the `Follower` and `Answerer` **Designs**. A Design is a reusable bundle of functionality that extends Pieces with some kind of behavior or ability. Designs can do a number of things, including spawning auxiliary actors called **Figures**, making connections and bindings, adding methods to Subjects, and registering callbacks for various events. The `Follower` Design extends a Piece to follow a mesh leader, allowing it to be monitored, managed, and giving it the ability to log to the leader's centralized log. The `Answerer` Design extends the Piece to answer RPCs. It serves any methods on the Subject that were defined in the Sketch's `RPC` module.