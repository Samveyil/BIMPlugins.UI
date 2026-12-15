# BIMPlugins.UI

[![Revit 2019+](https://img.shields.io/badge/Revit-2019%2B-blue.svg)](https://github.com/Samveyil/BIMPlugins.UI)
[![Visual Studio 2026](https://img.shields.io/badge/Visual%20Studio-2026-blue)](https://github.com/Samveyil/BIMPlugins.UI)
[![Nuke](https://img.shields.io/badge/Nuke-Build-blue)](https://nuke.build/)
[![License MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Samveyil/BIMPlugins.UI/blob/master/LICENSE.txt)
[![NuGet](https://img.shields.io/nuget/v/BIMPlugins.UI.svg)](https://www.nuget.org/packages/BIMPlugins.UI)

Extension methods to build the Revit ribbon: panels, buttons, combo boxes, text boxes and stacked items,
with images for the light and dark themes and localized texts.

## Installation

```xml
<PackageReference Include="BIMPlugins.UI" Version="1.*" />
```

One package for all Revit versions:

| Revit       | Target framework of the add-in |
|-------------|--------------------------------|
| 2019 – 2020 | `net47`                        |
| 2021 – 2024 | `net48`                        |
| 2025+       | `net8.0-windows` or later      |

The package does not include `RevitAPI.dll`, `RevitAPIUI.dll` and `AdWindows.dll`, reference them separately.

```C#
using BIMPlugins.UI;
using BIMPlugins.UI.Utils;   // RibbonThemeUtils, RibbonModifyUtils
```

## Panels

```C#
public class App : IExternalApplication
{
    private RibbonPanel panel;

    public Result OnStartup(UIControlledApplication application)
    {
        panel = application.CreatePanel("BIMPlugins", "Tools");   // tab and panel

        panel.CreatePushButton<WallsCommand>("Walls")
            .SetLargeImage("Resources/walls-light.png")
            .SetToolTip("Create walls")
            .SetLongDescription("Creates walls along the selected lines.")
            .SetContextualHelp("https://github.com/Samveyil/BIMPlugins.UI");

        return Result.Succeeded;
    }

    public Result OnShutdown(UIControlledApplication application)
    {
        panel.Remove();
        return Result.Succeeded;
    }
}
```

Without a tab name the panel goes to the Add-Ins tab. `CreatePanel` always creates a new panel,
`CreateOrSelectPanel` returns the existing one if there is a panel with this name.

## Buttons

```C#
var button  = panel.CreatePushButton<Command>();                       // the text is the class name
var guarded = panel.CreatePushButton<Command, AvailableOnDocument>("Run");
var toggle  = panel.CreateToggleButton<ToggleCommand>("Toggle");

var pulldown = panel.CreatePulldownButton("Tools",
    panel.NewPushButtonData<CommandA>("A"),
    panel.NewPushButtonData<CommandB>("B"));
pulldown.CreatePushButton<CommandC>("C");

var split = panel.CreateSplitButton(
    panel.NewPushButtonData<CommandA>("A"),
    panel.NewPushButtonData<CommandB>("B"));

var radio = panel.CreateRadioButtonGroup(
    panel.NewToggleButtonData<ModeACommand>("Mode A"),
    panel.NewToggleButtonData<ModeBCommand>("Mode B"));

panel.Remove(button);
```

The same command can be added more than once. A command that implements `IExternalCommandAvailability`
controls its own availability.

## Combo boxes and text boxes

```C#
var comboBox = panel.CreateComboBox(
        panel.NewComboBoxMemberData("Option 1"),
        panel.NewComboBoxMemberData("Option 2"))
    .SetWidth(150)
    .AddCurrentChanged((s, e) => TaskDialog.Show("ComboBox", e.NewValue.ItemText));

var textBox = panel.CreateTextBox()
    .SetPromptText("Search")
    .SetWidth(200)
    .AddEnterPressed((s, e) => TaskDialog.Show("TextBox", ((TextBox)s).Value?.ToString()));
```

## Stacked items

Create the items in the panel first, then stack them:

```C#
panel.RowStackedItems(button1, button2, button3);      // small items, 3 per column
panel.RowLargeStackedItems(button4, button5);          // large items, 2 per column
panel.FlowStackedItems(button6, button7, button8);     // small items without text
```

## Images

`SetImage` (16 px), `SetLargeImage` (32 px) and `SetToolTipImage` take an `ImageSource` or a string:

| String | Example |
|---|---|
| Resource of the add-in, build action `Resource` | `Resources/walls.png` |
| File path, URL or pack URI | `C:\Images\walls.png` |
| Base64 | `iVBORw0KGgo...` |

- An image that cannot be found is skipped without an error.
- `SetLargeImage` also sets the small image. To use another one, call `SetImage` after it.
- `.ico` and `.tiff` files can contain several sizes, the best one for the screen DPI is used.

### Light and dark themes

Add two images that differ only in `light` and `dark` in the name, for example `walls-light.png` and `walls-dark.png`,
and set either of them. The button shows the one for the current theme. On panels from `CreatePanel` the image also
changes when the user switches the theme. Tooltip images do not follow the theme.

```C#
bool dark = RibbonThemeUtils.IsDark;
RibbonThemeUtils.ThemeChanged += (s, e) => { /* e.IsLight, e.IsDark */ };
```

## Localization

The first description is the default, the one for the Revit language overrides it:

```C#
panel.UpdateRibbonDescription(settings =>
{
    settings.Add<WallsCommand>(
        new RibbonDescription { Text = "Walls", ToolTip = "Create walls" },
        new RibbonDescription(LanguageType.French) { Text = "Murs", ToolTip = "Créer des murs" });

    settings.Add("Tools",
        d => d.Text = "Tools",
        d => { d.LanguageType = LanguageType.German; d.Text = "Werkzeuge"; });
});

bool french = LanguageExtension.IsFrench;
```

`Add<TCommand>` finds the button by the command class, `Add(name, ...)` finds any item by `RibbonItem.Name`,
`AddDefault` applies to all items of the panel. If a command is on the panel twice, `Add<TCommand>` changes only the first button.

## Tabs

```C#
panel.MoveToRibbonTab();                          // to the Modify tab
panel.MoveToRibbonTab("Manage");                  // to the tab with this id

RibbonModifyUtils.CreateRibbonPanel("BIMPlugins", button);   // new panel on the Modify tab
RibbonModifyUtils.RemoveRibbonPanel("BIMPlugins");
```

## Autodesk.Windows objects

For settings that the Revit API does not have:

```C#
var awItem  = button.ToAWRibbonItem();
var awPanel = panel.ToAWRibbonPanel();
var awTab   = panel.GetRibbonTab();

button.SetShowText(false).SetItemSize(Autodesk.Windows.RibbonItemSize.Standard);
```

## Credits

Based on [ricaun.Revit.UI](https://github.com/ricaun-io/ricaun.Revit.UI).

## License

[MIT](https://github.com/Samveyil/BIMPlugins.UI/blob/master/LICENSE.txt)
