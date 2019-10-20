## In this page
- [Adapters](#Adapters)
- [Button Item Control](#Button-Item-Control)
- [Other Configuration](#Other-Configuration)

## Adapters
The default edge control layer has `top, left, bottom, right, center` adapters, as follows: 
![](https://user-images.githubusercontent.com/25744224/67158506-80d4f100-f36b-11e9-9d79-e5b3648f117f.png)

You can [`add, remove, update`](#Button-Item-Control) items of any adapter.

## Button Item Control
```Objective-C
    static SJEdgeControlButtonItemTag const SJDemoButtonItemTag = 100;
   
    // Add item to top adapter
    {
        SJEdgeControlButtonItem *item = [[SJEdgeControlButtonItem alloc] initWithImage:[UIImage imageNamed:@"img_play"] target:self action:@selector(test) SJDemoButtonItemTag];
        [_player.defaultEdgeControlLayer.topAdapter addItem:item];
        [_player.defaultEdgeControlLayer.topAdapter reload];
    }
    
    // Remove
    {
        [_player.defaultEdgeControlLayer.topAdapter removeItemForTag:SJDemoButtonItemTag];
        [_player.defaultEdgeControlLayer.topAdapter reload]; 
    }

    // Update 
    {
        SJEdgeControlButtonItem *item = [_player.defaultEdgeControlLayer.topAdapter itemForTag:SJDemoButtonItemTag];
        // item.title = ...;
        // item.hidden = ...;
        item.image = ...;
        [_player.defaultEdgeControlLayer.topAdapter reload]; 
    }
```

## Other Configuration

```Objective-C
    SJEdgeControlLayer *controlLayer = self.player.defaultEdgeControlLayer;
    controlLayer.hiddenBackButtonWhenOrientationIsPortrait = YES;
    controlLayer.showResidentBackButton = YES;

    controlLayer.disabledPromptWhenNetworkStatusChanges = YES;
    controlLayer.showNetworkSpeedToLoadingView = YES; 

    controlLayer.hiddenBottomProgressIndicator = NO;
    controlLayer.bottomProgressIndicatorHeight = 3.0;
```
