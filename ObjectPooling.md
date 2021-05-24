## [IPooledObject](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/ObjectPooling/IPooledObject.cs)
### Methods
 - `void OnObjectSpawn()`

## [Pool](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/ObjectPooling/Pool.cs)
### Constructors
- `public Pool(string tag, GameObject prefab, int size, float influence = 1F)`
### Properties
 - `public string Tag { get; }`    

 - `public GameObject Prefab { get; }`   
 - `public int Size { get; }`   
 - `public float Influence { get; }`   

## [PoolCategory](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/ObjectPooling/PoolCategory.cs)
### Properties
 - `public string Name{ get; }` 
### Constructors
- `public PoolCategory(string name, params Pool[] pools)`

### Methods
- `public Pool GetPool(string tag)`   
Returns the pool specified, **null** if not found

- `public int AddPool(params Pool[] pools)`   
Add the pools to the category
- `public bool ContainsPool(string name)`   
Contains this pool by name
- `public bool ContainsPool(Pool pool)`   
Contains this pool 
- `public GameObject SpawnFromPool(Vector3 position, Quaternion rotation)`   
- `public GameObject SpawnFromPool(string poolTag, Vector3 position, Quaternion rotation)`
- `public string GetRandomPoolTag()`

## [PoolManager](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/ObjectPooling/PoolManager.cs)
### Properties
- `public static PoolManager Instance { get; }`

### Methods
- `public GameObject Spawn(string categoryName, string poolTag, Vector3 position, Quaternion rotation)`   

- `public GameObject Spawn(string categoryName, Vector3 position, Quaternion rotation)`   
- `public int AddCategory(params PoolCategory[] categories)`
- `public bool AddCategory(string categoryName, params Pool[] pools)`
- `public int AddPool(string categoryName, params Pool[] pools)`
- `public bool ContainsCategory(string name)`
- `public bool ContainsCategory(PoolCategory category)`
- `public PoolCategory GetCategory(string name)`
- `public string GetRandomPoolTag(string categoryName)`
- `public GameObject GetPrefab(string categoryName, string poolTag)`