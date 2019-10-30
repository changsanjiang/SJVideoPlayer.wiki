## In this page
- [Reinstall in the following way](#Reinstall-in-the-following-way)
- [Project configuration](#Project-configuration)
- [How to use](#How-to-use)


## Reinstall in the following way

```ruby
pod 'SJBaseVideoPlayer/IJKPlayer'
pod 'ijkplayerssl', :git => 'https://gitee.com/changsanjiang/ijkplayer.git'
pod 'SJVideoPlayer'
```

## Project configuration
Step 1:

Remove the extra items, retain only arm64 & arm64e.
![image](https://user-images.githubusercontent.com/25744224/67846368-132f7e80-fb3c-11e9-86cb-1079427f4e86.png)

Step 2:

Set bitcode to NO.
![image](https://user-images.githubusercontent.com/25744224/67846536-5984dd80-fb3c-11e9-9a05-1bac02f42df3.png)

## How to use 

```
// 1. import header file
#import "SJIJKMediaPlaybackController.h"

_player = SJVideoPlayer.player;
// 2. Switch playback control to SJIJKMediaPlaybackController
_player.playbackController = SJIJKMediaPlaybackController.new;
// 3. play video
_player.URLAsset = [SJVideoPlayerURLAsset.alloc initWithURL:URL];
```