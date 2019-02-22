
### The best way to understand the settings file is to Google search everything you don't fully understand.
However, here are some basics to get you started. Things that aren't mentioned here can be gone through by yourself, but this will get you started on your way.
#### You can learn more by:
-   Entering either the  `x32`  or  `x64`  folder, type  `cmd`  into the URL bar at the top, and hit  `ENTER`  to open Command Prompt in the current folder. (Or open Command Prompt, type cd and enter the full folder directory)
-   Then, typing "nv" and hit  `TAB`  to enter either "NVEncC" or "NVEncC64" automatically. Press  `SPACE`  and type either  `-h`  or  `--help`, and hit  `ENTER`  to read the full help file. This includes everything the command will run.

### The quickstart guide:
1. Open settings.bat with a text editor of your choice. Some are mentioned on the [Getting Started](https://github.com/TcNobo/TcNo-Transcoder/wiki/Getting-Started) page

You will be looking for lines that begin with **"set x=y"**.
These are the variables you'll be changing. You don't need to change any other file except for this one.
**"Set"** simply tells Windows to set variable **x** to value **y**.

 - **outFM:** Sets the output file format. Example: mp4
 - **audiocopy:** Chooses to copy audio (will keep format, disable if errors or incompatible a/v formats). Default: `1`. Leave it `Blank` to disable audio copy, and allow the next argument.
 - **audiocodec:** Chooses an output audio codec (Only use when `audiocopy` is left `Blank`). Default: `Blank`. Example: `audiocodec=aac`
 - **suf:** Set your output file's suffix. `_Proxy` is the default. 
 Setting it to `_Proxy` will transcode `test.mp4` into `text_Proxy.mp4` (Or the format you set above) -- This is Adobe Premiere Pro's default.
 - **outFLD:** Sets the output directory. `Blank by default`. Leave it blank will save your transcoded files to the input file's folder. Example: `D:\Documents` **WITHOUT a backslash (\) afterwards!**
 - **res:** Sets the output resolution. `640x320` is default. Example: 1280x720
 - **fps:** Sets the output FPS. `60` is default. Example: 30
 - **codec:** Sets the output codec. `h264` is default. Example: h264
	 - To see what arguments are available, enter either x32 or x64, and run "nvencc --check-formats" or "NVEncC64 --check-formats"
 - **profile:** Sets the encoder's profile. `high` is default. Example: baseline
 - **level:** Sets the encoder's level. `auto` is default. Example: 4.2
 - **preset:** Sets the encoder's preset. `performance` is default. Example: quality
 - **outdp:** Sets the encoder's Bit Depth. `8 is default`
 - **cudasch:** Sets how aggressively NVEncC will use your CPU. `spin` is default, and is the most demanding. NVEncC's default is `sync`
 - **decodemode:** Sets the `input decoder` to either Hardware (Native/CUDA) or software. `avhw native` is default.
 - **sar:** Sets the Sample Aspect Ratio. `1:1` is default.
 - **lookahead:** Sets the number of frames NVEncC looks ahead.
 - **GOPLen:** Sets the GOP Length. A higher number has more compression, but less quality. `0` is default.
 - **bframes:** Sets the number of consecutive B-frames. `3` is default.
 - **ref:** Sets the number of reference frames. `3` is default.
 - **mvpr:** Sets the MV Precision. `Q-pel` is default (and the highest quality).
Other options are half-pel and full-pel, decreasing in quality in that order.
- **cm:** Sets the Colormatrix profile. `undef` is default.

### h264 specific variables
**Make sure to set these to OFF if you're using HEVC or another codec.**
- **cabac:** `1` uses CABAC. Blank does not add --CABAC flag. `1` is default. `BLANK` if you're using a different codec.
- **deblock:** Adds --deblock filter flag. `on` default. `off` to use --no-deblock flag. `BLANK` if you're using a different codec.

### Variable Bitrate Settings
 - **bitrate:** Sets the bitrate, and/or encoding mode. `cqp 15` default. Can change to `vbr 3000` for a 3,000 Kbps VBR file, for example. See settings.bat for more info.
 - **vbrq:** If using VBR, enter a value, otherwise leave it `BLANK`. Set to a VBR target quality between 0 and 51.
 - **maxbr:** Sets the max bitrate, when using VBR. Leave it `BLANK` when not using VBR.

### Optional extras
 - **gpu:** Manually set which GPU to use. `BLANK` by default, will pick the best card to use automatically.
> To see which cards you can use, run the command "NVEncC --check-device" or "NVEncC64 --check-device", or run the program with the `-d` or `--devices` flag.
 - **bit:** Manually set Windows x32 or x64 here. `BLANK` by default.
 - **otherargs:** Set other arguments to be appended to the end of the command string here.
 - **ovrr:** **OVERRIDES EVERY SETTING PRIOR EXCEPT FOR OTHERARGS**
This lets you set everything yourself in the string here. Only do this if you understand what is being run.
The program will only add the `input` and `output` files, as well as pick the right NVEncC encoder (x32 or x64). Everything entered here will be stuck right on the end of the string, to be run by the encoder.
 - **afterCompletion:** Runs a command after a file is processed (happens with **every** file that is run. Every variable in TcNo-Transcoder.bat can be used here, but the one you'll likely use is `%outF%`, which is the output file of the transcode. For example: `set afterCompletion=ffmpeg -i "%outF%" "%outF%.mp3"` will be run as `ffmpeg -i "D:\Videos\p_Proxy.mp4" "D:\Videos\p_Proxy.mp4.mp3"`