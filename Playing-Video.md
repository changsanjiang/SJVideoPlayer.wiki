## In this guide
- [Create Instance](#Create-Instance)
- [Play A Video](#Play-A-Video)
- [Playback Control](#Playback-Control)
    - Play
    - Pause
    - Stop
    - refresh 
    - replay
    - seekToTime


## Create Instance

```swift
class ViewController: UIViewController {

    let player = SJVideoPlayer()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.view.addSubview(player.view)
        self.player.view.frame = .init(x: 0, y: 0, width: 300, height: 300)
        self.player.view.center = self.view.center
    }
    
}
```

## Play A Video
```swift
    if let url = URL.init(string: "http://.../demo.mp4") {
        self.player.urlAsset = SJVideoPlayerURLAsset.init(url: url)
    }
    
// the url also can be a fileURL
//    let url = URL.init(fileURLWithPath: ".../path/demo.mp4")
//    self.player.urlAsset = SJVideoPlayerURLAsset.init(url: url)
```

## Playback Control
tmp
```swift
tmp
```