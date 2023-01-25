### SaveManager
_Singleton_
Entrypoint for accessing the basic storing functionalities.

### ByteBuffer
A utility structure to handle sequential read/write operations on a generic byte buffer.

### SerializableSprite
A class that is able to serialize a `Sprite` natively on disk. Depending on the media, the data may require a lot of space.

### SerializableType
A class that is able to serialize a `Type` on disk.

### EncryptedData
A base class to inherit from if the data to save must be accessed exclusively from the device that created it.    
**Note** the data can be accessed only from the same device where the data was created. 