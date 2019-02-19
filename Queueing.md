## How to queue transcodes
You can queue transcodes to leave them going, say, overnight.
It's simple and can be done manually, or via the context menu (Right clicking on one and/or more files or folders)

### Via the context menu:
To right-click and add files/folders to the queue with one click, you need to run `extra\context menu\Add-Send-To.bat` first.
Once it's run, you will see a new item when you right-click a file or folder, labelled: "Add to TcNo Transcode Queue".
Clicking it will add it to the `queue.txt` file, which you could manually do below under the **Manually:** section.

#### Manually:
1. Create (if it doesn't already exist) a `queue.txt` file in the `extra` folder.
2. To add files and folders to the transcode queue, enter items using the template below:
	- Files: `"D:\folder\file.mp4"`
	- Folders: `"D:\folder"`

## Starting the queue:
Once you have a queue prepared, you can start `TcNo-Transcoder` as usual, and you'll be prompted if you'd like to start processing the queue.
If you'd like to start the queue from a shortcut, or command line, simply run:
`TcNo-Transcoder -q` or `TcNo-Transcoder --queue`, and the queue will be processed instantly.