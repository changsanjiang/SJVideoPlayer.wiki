## In this page
- [Reinstall](#Reinstall)
- [Project configuration](#Project-configuration)
- [How to use](#How-to-use)


## Reinstall

Reinstall in the following way
```ruby
source 'https://cdn.cocoapods.org/'
pod 'SJBaseVideoPlayer/IJKPlayer'
pod 'ijkplayerssl', :git => 'https://gitee.com/changsanjiang/ijkplayer.git'
pod 'SJVideoPlayer'
```

注意: 如果podfile中包含了`use_frameworks!`, 请参考[这里](https://github.com/changsanjiang/SJVideoPlayer/issues/247#issuecomment-603260385)

## Project configuration
Step 1:

Remove the extra items, retain only arm64 & arm64e.
![image](https://user-images.githubusercontent.com/25744224/67846368-132f7e80-fb3c-11e9-86cb-1079427f4e86.png)

Step 2:

Set bitcode to NO.
![image](https://user-images.githubusercontent.com/25744224/67846536-5984dd80-fb3c-11e9-9a05-1bac02f42df3.png)

## How to use 

```Objective-C
// 1. import header file
#import "SJIJKMediaPlaybackController.h"

_player = SJVideoPlayer.player;
// 2. Switch playback control to SJIJKMediaPlaybackController
_player.playbackController = SJIJKMediaPlaybackController.new;
// 3. play video
_player.URLAsset = [SJVideoPlayerURLAsset.alloc initWithURL:URL];
```