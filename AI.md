## [Memory](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/AI/Memory.cs)
### Constructors
- `public Memory()`
### Methods
- `public void Remember(params MemoryModule[] modules)`   
Add the memory modules   

- `public bool Knows(object obj)`   
Whether the memory has knowledge of the object   
- `public List<MemoryModule> GetAllMemories()`   
Get all the memory modules
- `public T[] GetAllMemories<T>(Predicate<MemoryModule> predicate, Converter<MemoryModule, T> mapper)`   
Get all the memory modules that matches the predicate and convert them with the mapper
- `public MemoryModule Get(object value)`   
Get the memory module that corresponds to the value, returns **null** if not found
- `public bool Forget(object memory)`   
Forget the specified object, returns **true** if the object was forgotten
- `public int ForgetAll(Predicate<MemoryModule> Predicate)`   
Forget the specified memory modules, returns the number of forgotten modules
- `public bool Forget(MemoryModule module)`   
Forget the specified memory module
- `public void Amnesia()`   
Forget all the modules
- `public bool IsValidMemory(MemoryModule module)`   
Whether the specified module still has a valid object

----- 

## [MemoryModule](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/AI/MemoryModule.cs)
### Constructors
- `public MemoryModule(object memory, float remembranceTime)`

### Properties
- `public float RemembranceTime { get; }`   
The current remembrance time of the module   

- `public float InitialRemembranceTime { get; private set; }`   
The initial remembrance time of the module
- `public object Memory { get; private set; }`   
The memory object

### Methods
- `public void Reset(float remembranceTime = -1)`   
Reset the module remembrance time to the specified remembrance time, if -1 is passed, reset it to the initial remembrace time of the module   

- `public void TimeStep(float step)`   
Decrease the remembrance time of the module by **step** seconds
