## The Problem
Simulating the implementation of frame classes in _World of Warcraft_ has never been easy: Lua does not support classes by default and frames cannot be dealloc once created. Even further, frames can be assigned to xml templates and global names, which cannot be changed once set.

## The Solution
On the other hand, creating frames is extremely simple:

	frame = CreateFrame('Frame', 'SomeFrame', MyParent, 'SomeTemplate')

Why is not creating classes this simple? Poncho has been designed with that exact purpose in mind. Using Poncho, creating a class is simple as:

	class = CreateClass('Frame', 'SomeFrame', MyParent, 'SomeTemplate')
	
Frames can then be created by calling the class object itself:

	frame = class()
	
## Next
Interested? Then follow to [Getting Started](wiki/Getting-Started.md).
