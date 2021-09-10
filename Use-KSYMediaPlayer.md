## In this page
- [Reinstall](#Reinstall)
- [How to use](#How-to-use)


## Reinstall

Reinstall in the following way
```ruby
  source 'https://cdn.cocoapods.org/'

  pod 'SJBaseVideoPlayer/KSYMediaPlayer'
  pod 'SJVideoPlayer'
  pod 'KSYMediaPlayer_iOS/KSYMediaPlayer_vod', :podspec => 'https://raw.githubusercontent.com/ksvc/KSYMediaPlayer_iOS/master/KSYMediaPlayer_iOS.podspec'
```

## How to use 

```Objective-C
// 1. import header file
    #import <SJBaseVideoPlayer/SJKSYMediaPlayerPlaybackController.h>

    _player = SJVideoPlayer.player;
// 2. Switch playback control to SJKSYMediaPlayerPlaybackController
    _player.playbackController = SJKSYMediaPlayerPlaybackController.new;
// 3. play video
    SJVideoPlayerURLAsset *asset = [SJVideoPlayerURLAsset.alloc initWithURL:SourceURL0];
    _player.URLAsset = asset;
```