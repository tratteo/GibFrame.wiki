The Object pooling paradigm allows object to be reused runtime. Instead of destroying and instantiating, the pooling paradigm initializes the objects in pools and selects them from these pools when they are needed.   

**Important**: 
When working with the Object pooling paradigm remember that the objects need to be deactivated with `gameObject.SetActive(false)`, instead of destroyed. Moreover, since the objects are instantiated once at the initialization of the pool, the `Awake` and `Start` methods of Unity will be called only once. Implementing the interface `IPooledObject` allows the function `OnObjectSpawn()` to be called everytime the object is selected from the pool.

### Note   
Due to the development of the Unity native object pooling package, the following framework is not mantained at the moment.

-----

**IPooledObject**   
Interface for a pooled object.


**PoolCategory**   
A category of pooled objects.


**PoolManager**    
_Component_  
The singleton responsible for handling pooled objects and categories.
