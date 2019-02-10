# What is Cadump
> Cadump is a `very differt to what you are used to` high-level scripting language compiled to C++

It doesn't use conventional methods, there are only objects functioning like nested functions (they have a return value)

# Main principles
- every object has stdin, stdout
- every object has child stderr object, except for stderr object
- its parent's responsibility to handle errors
- everything is an object, either nested or not
- every object has array of its children accesible by their name or index
- every object is ambiguous
- unspecified left side of stdin/stdout in an object defaults to parent's stdin/stdout
- all, even nested objects are accessible by their parents
- objects are destroyed once made `nil`
- objects are truly pure => they can only acces their own child objects or arguments
- program ends by stdout on the root object
