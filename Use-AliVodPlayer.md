## In this page
- [Reinstall](#Reinstall)
- [How to use](#How-to-use)


## Reinstall

Reinstall in the following way
```ruby
  source 'https://cdn.cocoapods.org/'

  pod 'SJBaseVideoPlayer/AliVodPlayer'
  pod 'SJVideoPlayer'
```

## How to use 

```Objective-C
// 1. import header file
#import "SJAliyunVodPlaybackController.h"

_player = SJVideoPlayer.player;
// 2. Switch playback control to SJAliyunVodPlaybackController
_player.playbackController = SJAliyunVodPlaybackController.new;
// 3. play video
_player.URLAsset = [SJVideoPlayerURLAsset.alloc initWithAliyunVodModel:[SJAliyunVodURLModel.alloc initWithURL:VideoURL_Level1]];
```