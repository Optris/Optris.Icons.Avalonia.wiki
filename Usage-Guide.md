# Usage Guide

This guide covers all the ways to display and customize icons. See [Getting Started](Getting-Started) for initial setup.

## Icon control

The `Icon` control is the primary way to display an icon:

```xml
<i:Icon Value="fa-solid fa-anchor" />
```

### Sizing

Icon size is controlled by `FontSize` (inherited from `TemplatedControl`):

```xml
<i:Icon Value="fa-solid fa-anchor" FontSize="32" />
```

If not set, `FontSize` is inherited from the parent control.

### Icons that are larger than their box

`FontSize` sets the size of the icon's box, which is the icon's viewBox. Some icons are drawn larger than this box on purpose. Many Font Awesome 7 icons do this, for example `gear`, `lock` and the label of `file-pdf`, usually by up to an eighth of the icon size per side.

The `Icon` control and `IconImage` draw these parts outside the box, the same way Font Awesome's own `overflow: visible` does. Every icon keeps the same scale and position, so icons line up with each other.

What to keep in mind:

- A parent that clips its content cuts these parts off again. When an icon sits at the edge of a control with `ClipToBounds="True"`, give the icon a margin, or the parent some padding, of about an eighth of the `FontSize`.
- Menu items of the Fluent theme show their icon in a small clipping box, so the parts outside the box are cut off there.
- To clip a single icon to its own bounds, set `ClipToBounds="True"` on the `Icon`.

Versions up to 12.1.0 clipped every icon to its box.

### Color

Use the `Foreground` property:

```xml
<i:Icon Value="fa-solid fa-anchor" Foreground="DodgerBlue" />
```

## Attached property on Button / ContentControl

Use `Attached.Icon` to add an icon to any `ContentControl` (Button, ToggleButton, etc.):

```xml
<Button i:Attached.Icon="fa-solid fa-save" />
```

This replaces the button's `Content` with an `Icon` control. The icon inherits the button's `Foreground` and `FontSize`.

## Attached property on MenuItem

Use `MenuItem.Icon` to set the icon on a menu item:

```xml
<MenuItem Header="Settings" i:MenuItem.Icon="fa-solid fa-gear" />
```

## IconImage (Image source)

Use `IconImage` as the source of an Avalonia `Image` control for more control over rendering:

```xml
<Image Width="48" Height="48">
  <Image.Source>
    <i:IconImage Value="fa-solid fa-anchor" Brush="DodgerBlue" />
  </Image.Source>
</Image>
```

`IconImage` properties:
- `Value` -- the icon identifier string
- `Brush` -- fill color (defaults to black)
- `Pen` -- stroke pen (defaults to no stroke)

## Animations

Two built-in animations are available via the `Animation` property:

### Spin

Smooth continuous 360-degree rotation (2-second loop):

```xml
<i:Icon Value="fa-solid fa-sync" Animation="Spin" />
```

### Pulse

Stepped rotation in 8 discrete increments (2-second loop), giving a "ticking" effect:

```xml
<i:Icon Value="fa-solid fa-spinner" Animation="Pulse" />
```

## Styling with Avalonia selectors

You can style icons using standard Avalonia style selectors:

```xml
<Style Selector="i|Icon">
  <Setter Property="FontSize" Value="20" />
  <Setter Property="Foreground" Value="Gray" />
</Style>
```

Target specific animations:

```xml
<Style Selector="i|Icon[Animation=Spin]">
  <Setter Property="Foreground" Value="Green" />
</Style>
```

## Data binding

Bind the `Value` property to dynamically change icons:

```xml
<i:Icon Value="{Binding CurrentIcon}" FontSize="24" />
```

```csharp
public class MyViewModel : INotifyPropertyChanged
{
    private string _currentIcon = "fa-solid fa-play";

    public string CurrentIcon
    {
        get => _currentIcon;
        set { _currentIcon = value; OnPropertyChanged(); }
    }

    // Toggle between play and pause
    public void Toggle()
    {
        CurrentIcon = CurrentIcon.Contains("play")
            ? "fa-solid fa-pause"
            : "fa-solid fa-play";
    }
}
```

## See also

- [Icon Packs](Icon-Packs) -- naming conventions and how to browse available icons
- [API Reference](API-Reference) -- full list of classes and properties
