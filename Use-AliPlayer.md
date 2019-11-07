## In this page
- [Reinstall](#Reinstall)
- [How to use](#How-to-use)


## Reinstall

Reinstall in the following way
```ruby
  source 'https://cdn.cocoapods.org/'

  pod 'SJBaseVideoPlayer/AliPlayer'
  pod 'SJVideoPlayer'
  pod 'AliPlayerSDK_iOS', :git => 'https://gitee.com/changsanjiang/AliPlayerSDK.git'
```

## How to use 

```Objective-C
// 1. import header file
#import "SJAliMediaPlaybackController.h"

_player = SJVideoPlayer.player;
// 2. Switch playback control to SJAliMediaPlaybackController
_player.playbackController = SJAliMediaPlaybackController.new;
// 3. play video
AVPUrlSource *source = [AVPUrlSource.alloc urlWithString:@"https://....mp4"];
_player.URLAsset = [SJVideoPlayerURLAsset.alloc initWithSource:source];
```