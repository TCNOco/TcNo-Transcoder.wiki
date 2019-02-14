
# Welcome to the TcNo Transcoder Wiki!
### Here you will find info that will help you on your journey of:
- **Transcoding single and multiple files**, using **NVENC**, while **keeping audio tracks as is**. No more hassling with Multi-track audio and figuring out what commands to run.
- **Creating 'proxy' or 'scratch' video files** for editing software like Adobe Premiere Pro, **with multitrack audio**. Premiere, for example, needs the source and scratch files to have matching audio tracks. It will, however, not transcode a file and keep multiple audio tracks.

Where do you begin?
**Getting Started** -- Your first few steps with TcNo Transcoder.
**Settings** -- You need to change some things before you start rendering. Learn how to do so, here.
**Updating** -- Learn how to keep the software up to date, here.

For **NVEncC Requirements** see: https://github.com/rigaya/NVEnc


# Getting Started
### It's always nice to see a new face around here :)
**Before we get started:**
Consider `settings.bat` a template file.
You will need to change this **every time** you want to change the transcode settings. Proxy files and other mass transcoding operations have the same settings that are used over each one. It's easier to have it this way.
Set and forget.

To better learn the software, cut a 1 minute portion of video out (or less): For quick transcoding, so you can see the impact of your settings. There's no need to wait for it to go through a long video, and then find out things aren't as you'd hoped.

## To begin:
 - Head to https://github.com/TcNobo/TcNo-Transcoder/
 - Click `Clone or download` and then `Download ZIP`
 - Extract to a folder that you can easily access (You will be returning here to use the program)
 - Open `settings.bat` with a text editor of your choice. Preferrably, use one with code highlighting. 
 Some good examples are:
	 - [Microsoft Visual Studio Code](https://code.visualstudio.com/)
	 - [Notepad++](https://notepad-plus-plus.org/download/v7.6.3.html)
 - Edit the settings to how you'd like. This is where you tell the program how to export your transcode jobs (See Settings for more info)
 It's already set up to my 360p Premiere Pro Proxy file settings. It should be simple to build on.
 - Save your settings

## To begin transcoding:
#### Either:
 - Open `NVEncC.bat` (Recommended for beginners)
	 1. When prompted, `Drag and Drop` your video file into the program.
	 2.  Click the Command Prompt window (To make sure it's selected) and press `ENTER`
	 3. Press ENTER if you are happy with the folder it is in.
	 4. The program will show you your current settings, and the command that will be run. Check everything and see if you're happy. If you're interested in learning what these things mean:
		 - Enter either the `x32` or `x64` folder, type `cmd` into the URL bar at the top, and hit `ENTER` to open Command Prompt in the current folder. (Or open Command Prompt, type cd and enter the full folder directory)
		 - Type "nv" and hit `TAB` to enter either "NVEncC" or "NVEncC64" automatically. Press `SPACE` and type either `-h` or `--help`, and hit `ENTER` to read the full help file. This includes everything the command will run.

**OR**
 - Drag and Drop one or multiple video files **directly onto** `NVEncC.bat`
	 - This will automatically run the command with only ONE check, asking you to enter `y` or `n` and hit `ENTER`
	 - This is what you'll be using once you understand how the settings file works.
	 Consider the settings file a template, that will be used across all the videos you drag and drop video files into it.

Once the transcode is complete, you're free to use the file as you wish.
If this is your first (or one of your first) times using TcNo Transcoder, then check the output file to make sure it meets your expectations. If it does not, change a few more settings in `settings.bat` and run the transcode again.