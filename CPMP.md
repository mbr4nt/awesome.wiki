# What's CPMP anyway?

As of right now, it's the highlevel design for the awesome lib.

Consists of:

- Controller
- PropBag
- Model
- Product

## The flow

![image](https://cloud.githubusercontent.com/assets/12057269/21558290/0a812d3e-cdfd-11e6-8fa8-8becdc1493cf.png)

### The Controller

The controller has a pointer to the propBag, the model and the product. It's the only component which is aware of all the others. After all, it controls things.

Is what interacts with the CET snapper protocol. If we ever end up implementing snapper methods somewhere else, then there's problem something we're not doing right.

The programmer needs to be free to start it off (inherit) from any snapper. That's important so we don't miss the ability to leverage snapper behavior from the seemingly hundreds of core or abstract package snappers out there.

Parts of the snapper protocol can be thought of as input events. The controller handles all of them. Things like quick property changed, or invalidated, or connected, or manipulator drag, etc. The controller listen to those (as needed) and responds to them by updating propBag values.

By setting the propBag values, a cascade of events will take place inside propBag which will cause it to update the model. Next, the controller notifies the product about the model update. The product will then flush all its cache.

The controller binds the product's methods to snapper output methods such as get3D, drawGraphs, etc. The calls to the product methods will generate the outputs when first called and cache them until a new model update cycle takes place again.

### The PropBag

The bad of props is the contract between the user and the manufacturer. That is because it holds all the properties we will let the user spec. It also contains the domains of possible values for its properties. Widths, heights, materials, everything. Note that it's not everything a product offers, but rather everything this solution defines as modifiable. For instance, maybe your product has several parts with individually order-able parts, which would technically let you pick a different finish for each. If your plan is to only let the user select one finish for everything, then your prop bag only has one finish prop which will probably fill lots of values in your model (the model should be more complete and flexible, and try to account for more complicated scenarios such as specials or very detail spec'ing).

The propBag is unaware of its controller. it's also unaware of the product. It has a pointer to the model and updates it when properties change.

It can be fully tested via code. Properties have change events that do not depend on UI elements.

### The Model

Although the most important piece, not a lot to be said about it. 

It shouldn't have any intelligence or any reactive code.

It's absolutely unaware of everything else. Should not contain methods, just fields. Avoid complex types, except for Material3D. Stick to points, lines, distances, etc. 

It's the contract between the programmers and the geometry builders in your team. 

### The Product

The product is unaware of controller and propbag. It just cares about the model. Based on the model, it can validate if the conditions make sense. And It can get all the geometry together. Also, put together a list of parts.

All that stuff will be exposed to the snapper protocol via the controller. The controller knows when to come get them.

The product only processes information on demand. The 3D will get generated JIT, same with everything else, then cached for the future. When the product gets notified by the controller that model has changed, it doesn't re-process its data. Rather, it flushes its cache. That way, we make sure if we get several prop changes before any output is needs again, then we only re-process the data once.

## About re-usability 

Because the propBag is unaware of the controller, it can be coupled to different ones. That makes it easy for you to have multiple ways to interact with the user (multiple controllers) and still operate the same properties which will then supply a model you can use with the same product.

Now, if you need a deeper change in how you interact with the user, you might need a new propBag too. Let's say in this "mode" you are going to open more props to be configured. Maybe now you allow specials? No problem, make a new controller and a new propBag capable of operating the same model and product. All your validation, 3d, 2d and part list will be there unchanged.

