## In this page
- [Reinstall](#Reinstall)
- [How to use](#How-to-use)


## Reinstall

Reinstall in the following way
```ruby
  source 'https://cdn.cocoapods.org/'

  pod 'SJBaseVideoPlayer/PLPlayer'
  pod 'SJVideoPlayer'
```

## How to use 

```Objective-C
// 1. import header file
    #import <SJBaseVideoPlayer/SJPLPlayerPlaybackController.h>

    _player = SJVideoPlayer.player;
// 2. Switch playback control to SJPLPlayerPlaybackController
    _player.playbackController = SJPLPlayerPlaybackController.new;
// 3. play video
    SJVideoPlayerURLAsset *asset = [SJVideoPlayerURLAsset.alloc initWithURL:SourceURL0];
    asset.pl_playerOptions = PLPlayerOption.defaultOption;
    _player.URLAsset = asset;
```