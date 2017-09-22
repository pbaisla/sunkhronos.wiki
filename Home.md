## Welcome to the sunkhronos wiki!

Sunkhronos is a tool that can be used for synchronising a folder on one device with a folder on another device.

Start a server on one device with `sunkhronos serve` and specify the folder to sync.

On the other device, run `sunkhronos connect` while specifying the folder to sync.

Both folders will now be in sync.

**Note**: Nested folders will not be synced. Only files which are the immediate children of the folder will be synced.

## Scenarios

Sunkhronos tries to resolve conflicts in a non-destructive way. This means that both copies of conflicting data will be present in the synced files. A [three-way merge](https://en.wikipedia.org/wiki/Merge_(version_control)#Three-way_merge) between the file on DEVICE_ONE, the file on DEVICE_TWO and the file contents at the time of the last sync is done to achieve this. The following is a list of the behaviour of sunkhronos for all the identified and handled scenarios:

|   | Scenario | Behaviour |
| - | -------- | --------- |
| 1 | File deleted on one device but not on the other | Delete file on other device also |
| 2 | Same file deleted on both devices | No action. File remains deleted on both devices |
| 3 | File created on one device | Create same file on other device also |
| 4 | File with same name created on both devices | Overwrite the created file on both devices with the merged contents of the created files |
| 5 | File `filename` created on DEVICE_ONE and on DEVICE_TWO a file `anotherfile` was renamed to `filename` | Delete `anotherfile` on DEVICE_ONE. On both devices overwrite `filename` with the merged contents of `DEVICE_ONE:filename` and `DEVICE_TWO:anotherfile`|
| 6 | File `filename` created and file `anotherfile` modified on DEVICE_ONE and on DEVICE_TWO a file `anotherfile` was renamed to `filename` | Overwrite `filename` on both devices with merged contents of `DEVICE_ONE:filename` and `DEVICE_TWO:anotherfile`. Overwrite `anotherfile` on both devices with contents of `anotherfile` |
| 7 | File modified on one device but not on the other | Overwrite the file on the other device with the contents of the file from the device it was modified on |
| 8 | Same file modified on both devices | Overwrite the file on both devices with the merged contents of the modified files |
| 9 | File renamed on one device | Rename file on other device also |
| 10 | File renamed on both devices with the same new filename | No action. Files are already in sync |
| 11 | File renamed on both devices with different new names | Files with both names will be created on both devices |
| 12 | File deleted on one device but same file modified on other device | File will be created again on the device it was deleted on and it will have the contents of the modified file |
| 13 | File deleted on one device but renamed on other device | The renamed file will be created with the new filename on the device which deleted the file |
| 14 | File modified and renamed on one device and unchanged on the other device | File will be modified and renamed on the other device also |
| 15 | File modified and renamed on both devices | Both renamed files will be created on both devices |