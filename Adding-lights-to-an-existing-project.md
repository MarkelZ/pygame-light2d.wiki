This section covers two different ways to add lighting effects to an already existing project. 

The first method requires minimal changes to the source code of the project, in exchange of being less computationally efficient than the second method. This method is most convenient for quickly checking out how lighting effects look in your project. It is also worth mentioning that the method is not too inefficient, since it should add less than 5 ms per frame of overhead in most cases.

The second method is more involved, as it requires changing most of the code that concerns loading and rendering sprites/textures. The benefit of this method is that the project should run faster than it did when it had no lighting effects. The reason for this is that all the slow rendering done by `pygame` is replaced by the fast `OpenGL` calls that the lighting engine uses.


# Method 1


# Method 2
