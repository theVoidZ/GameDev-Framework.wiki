# Garbage Collector
A Garbage collector is devoted to __physically__ destroy objects the scene.

# Junkyard ... really ?
Every scene manages a set of game objects during its lifetime. When it needs a new objects, it allocates it. And when does not need an object anymore, it discards it.

During the discard process, the scene is __not responsable__ for the physical destruction of the object, it will just send it to a special place called __junkyard__ and disables its activities.

The Junkyard is a __container__ that holds destroyed objects where the destroy action is requested from the owner scene. 

Afterward, when attaching a __GarbageCollector__ component to a scene, it will binds with its junkyard in order to process items & physically destroy the objects.

>The __reason__ for creating a __junkyard__  is to separate the GarbageCollector from the kernel-code and allow the creation of varity of GarbageCollector.
However, the *junkyard* container has a specific signature.

#### Garbage Collection mechanism
![garbage](http://image.k-upload.com/view-img-norm_2016-08-24-105526aafgarbagecolle.png "Garbage Collection")