In a sense, Poncho-2.0 is implemented as a class itself, from which all others can derive from. Therefore, Poncho provides multiple methods by default to generated classes. These methods can be defined into three categories:
* **Static**, which should only be called by class objects.
* **Instance**, which should only be called by frame objects.
* **Flexible**, which can be called by both.

Classes can then be implemented by adding new methods or overwriting existing ones. In fact, some functionality is purposely divided into smaller methods, to allow for easier overwriting of default behavior.

# Static Methods
#### `class:NewClass([frameType] [,name] [,template])`
Creates a new class that inherits `class`, with the given `frameType` and xml `template`. If `name` is a string, constructed frames will be given global names with increasing IDs. The class will be abstract if no `frameType` is provided.

#### `class:New([parent])`
Retrieves an inactive frame or constructs a new one based on this `class`.

#### `class:Construct()`
Generates a new frame based on this `class`. Called by `class:New`.

#### `class:Bind(frame)`
Gives any existing frame the proprieties of belonging to `class`. Called by `class:Construct`.

#### `class:IsAbstract()`
Returns whether the `class` is abstract (incapable of constructing frames, only defined for inheritance).