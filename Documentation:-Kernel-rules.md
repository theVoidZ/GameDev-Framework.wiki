# Kernel rules
The kernel rules is a __set__ of rules used by the game-logic (**GameInfo**) and imposed on __components__ in order to allow/deny the adding/removal of a component.

#### When to apply rules
* When a component *c1* __requires__ one or several components in order to function.
	* __on_add__: Cant be added unless all the components are available
	* __on_remove__: Cant be deleted unless the depended components are removed first
	
	
> SpriteRenderer __requires__ Transform

> TimeKeeper __requires__ Chrono

* When a component is restricted for a specific type of *host Object* only.
	* __on_add__: The component requires additionnaly to the first same rule, a __specific__ type of host object.
	* __on_remove__: Same as the previous rules.
	
> TimeWinder __must be on__ GameInfo __or__ Scene

> GarbageCollector __must be on__ Scene

* When a *Host Object* impose limitation on the number of active instances.
	* __on_add__: Previous rules are considered, in addition, a check on the number of instance is performed, if it exceeds, the __add__ operation is aborted.
	* __on_remove__: Same as the previous rules
	
> Transform __is__ one

> SpriteRenderer __is__ one

> Collider __is__ multiple 


 