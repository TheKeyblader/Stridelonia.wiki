Windows are the only way to render something on stride with Avalonia.
To allow good interaction with stride with added additional properties.

here an example of additional property
```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:s="clr-namespace:Stridelonia;assembly=Stridelonia.Avalonia"
        s:WindowExtensions.RenderGroup="31">
</Window>
```

So let see what we have

### Is2D
It allows defining if your window is rendered to the screen or 3d space.
By default your window will be on the screen
```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:s="clr-namespace:Stridelonia;assembly=Stridelonia.Avalonia"
        s:WindowExtensions.Is2D="False">
</Window>
```
### RenderGroup
Allow changing the render group used by stride to render the window.
You can use this to solve the problem of [clean UI](https://github.com/herocrab/StrideCleanUI).
default to render group 0
```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:s="clr-namespace:Stridelonia;assembly=Stridelonia.Avalonia"
        s:WindowExtensions.RenderGroup="31">
</Window>
```
### Zindex
Basically the same as Z-index from [CSS](https://css-tricks.com/almanac/properties/z/z-index/).
Topmost will also work from [Avalonia](http://reference.avaloniaui.net/api/Avalonia.Controls/WindowBase/83FCB77B)
```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:s="clr-namespace:Stridelonia;assembly=Stridelonia.Avalonia"
        s:WindowExtensions.ZIndex="1">
</Window>
```

### HasInput
Define if the window will receive input events.
by default is true
```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:s="clr-namespace:Stridelonia;assembly=Stridelonia.Avalonia"
        s:WindowExtensions.HasInput="False">
</Window>
```

### Position3D
Actually, Position from Avalonia also work, but it hard to position something in 3d with a vector2
So Position3D is here
Actually, converters do not work correctly. so it better to use code.
```CSharp
WindowExtensions.SetRenderGroup(this, 31);
```
### Rotation3D
Rotation3D is only for 3d space, but you can render transform from [Avalonia](https://avaloniaui.net/docs/quickstart/from-wpf#rendertransforms-and-rendertransformorigin)(the best I could find)
Same as Position3D is better to use code.
```CSharp
WindowExtensions.SetRotation3D(this, Quaternion.RotationY(360));
```


 