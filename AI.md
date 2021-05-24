## [Memory](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/AI/Memory.cs)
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