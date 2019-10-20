## In this page
- [Button Item Control](#Button-Item-Control)
- ...

## Button Item Control
```Objective-C
    static SJEdgeControlButtonItemTag const SJDemoButtonItemTag = 100;
   
    // Add item to control layer
    {
        SJEdgeControlButtonItem *item = [[SJEdgeControlButtonItem alloc] initWithImage:[UIImage imageNamed:@"img_play"] target:self action:@selector(test) SJDemoButtonItemTag];
        [_player.defaultEdgeControlLayer.topAdapter addItem:item];
        [_player.defaultEdgeControlLayer.topAdapter reload];
    }
    
    // Remove item
    {
        [_player.defaultEdgeControlLayer.topAdapter removeItemForTag:SJDemoButtonItemTag];
        [_player.defaultEdgeControlLayer.topAdapter reload]; 
    }

    // Update Item
    {
        SJEdgeControlButtonItem *item = [_player.defaultEdgeControlLayer.topAdapter itemForTag:SJDemoButtonItemTag];
        // item.title = ...;
        // item.hidden = ...;
        item.image = ...;
        [_player.defaultEdgeControlLayer.topAdapter reload]; 
    }
```