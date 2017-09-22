## Welcome to the sunkhronos wiki!

Sunkhronos is a tool that can be used for synchronising a folder on one device with a folder on another device.

Start a server on one device with `sunkhronos serve` and specify the folder to sync.

On the other device, run `sunkhronos connect` while specifying the folder to sync.

Both folders will now be in sync.

**Note**: Nested folders will not be synced. Only files which are the immeadiate children of the folder will be synced.