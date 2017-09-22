## Welcome to the sunkhronos wiki!

Sunkhronos is a tool that can be used for synchronising a folder on one device with a folder on another device.

Start a server on one device with `sunkhronos serve` and specify the folder to sync.

On the other device, run `sunkhronos connect` while specifying the folder to sync.

Both folders will now be in sync.

**Note**: _Nested folders will not be synced. Only files which are the immediate children of the folder will be synced._

## How it works

The application works on client-server model but, is planned to be extensible to a P2P model. Messages between the client and server are sent as `json` where each json message must have a `type` key and may or may not have other data. 

The sunkhronos protocol works in the following way:

1. The client initiates the sync by connecting to the server and sending a message of type `changes` along with the changes that have happened on the client device since the last sync. If this is the first time the devices are syncing, then the changes data will list all the files present on the client's folder.
2. On receiving the `changes` message, the server identifies the the changes that have happened on the server device since the last sync in the same manner as the client.
3. The server then determines the actions that need to be performed on both the client and the server in order to arrive at a synchronised state.
4. The server sends a message of type `actions` to the client containing the actions that need to be performed on the client and a list of files whose contents the server requires in order to determine what should be written to the files in order to sync them.
5. The client replies with a message of type `data` containing the contents of all the files required by the server.
6. The server then determines what data should be written in each file that needs to be acted upon on both the client and the server.
7. The server sends a message of type `data` to the client containing the contents of the files the client needs in order to perform the actions it had previously received.
8. The client replies with a message of type `end` to close the connection with the server and performs the actions required to sync its folder with the server's folder. Once this is done, the client updates it's last sync state and creates a backup copy of the files in the folder.
9. The server closes its connection to the client and performs the actions required to sync its folder with the client's folder. Once this is done, the server updates it's last sync state and creates a backup copy of the files in the folder.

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