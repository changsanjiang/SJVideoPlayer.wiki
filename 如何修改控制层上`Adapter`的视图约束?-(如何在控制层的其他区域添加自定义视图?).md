如下, 在bottomAdapter的顶部区域添加自定义视图:

![301602300739](https://user-images.githubusercontent.com/25744224/95644897-8a131c80-0aec-11eb-9753-22155ea1364b.jpg)

代码实现:

```Objective-C
    UIView *redView = [UIView.alloc initWithFrame:CGRectZero];
    redView.backgroundColor = UIColor.redColor;
    // 添加自定义视图到底部容器视图中
    [_player.defaultEdgeControlLayer.bottomContainerView addSubview:redView];
    [redView mas_makeConstraints:^(MASConstraintMaker *make) {
        make.top.left.right.offset(0);
        make.height.offset(44);
    }];
    
    // 修改bottomAdapter的约束
    _player.controlLayerAppearObserver.appearStateDidChangeExeBlock = ^(id<SJControlLayerAppearManager>  _Nonnull mgr) {
        __strong typeof(_self) self = _self;
        if ( !self ) return;
        // 仅在控制层显示后更新约束
        if ( mgr.isAppeared ) {
            [self.player.defaultEdgeControlLayer.bottomAdapter mas_updateConstraints:^(MASConstraintMaker *make) {
                make.top.offset(44);
            }];
        }
    };
```