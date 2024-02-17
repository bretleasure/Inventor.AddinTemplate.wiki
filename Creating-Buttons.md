All buttons need to inherit the `InventorButton` class, which contains abstract methods for all of the required information for creating a button. There are also some optional properties and methods that can be used.

## Adding button to the Ribbon

The `InventorButton` class handles adding the button to the ribbon and executing the code when the button is clicked.

All button classes in this project will be loaded into the Inventor UI. A button can be prevented from being loaded by overriding the `Enabled` property to return false.

## Command Execution

The code that should run when the button is clicked should be placed in the `Execute()` method.

## Required Methods


| Name                                                             | Description                                                                                                                                                                                                                                |
|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Execute(`NameValueMap` context, `Inventor.Application` inventor) | This is the code that will execute when the button is clicked by the user. The `Inventor.Application` argument is the active instance of Inventor                                                                                          |
| GetRibbonName()                                                  | The internal name of the Ribbon the the button will be added to. See [Internal Naming](#internal-naming)                                                                                                                                   |
| GetRibbonTabName() | The name of the Ribbon Tab the button will be added to. If an Internal name of an existing Ribbon Tab is used, the button will be added to that Tab. Otherwise, a new tab will be created. See [Internal Naming](#internal-naming)         |
| GetRibbonPanelName() | The name of the Ribbon Panel the button will be added to. If an Internal name of an existing Ribbon Panel is used, the button will be added to that Panel. Otherwise, a new panel will be created. See [Internal Naming](#internal-naming) |
| GetButtonName() | The name of the button. This value will be shown as the text for the button if `ShowLabel` is set to true                                                                                                                                  |
| GetDescriptionText() | The description text for the button                                                                                                                                                                                                        |
| GetToolTipText() | the tool tip text for the button                                                                                                                                                                                                           |
| GetLargeIconResourceName() | The resource to be used as the Large Icon for the button. See [Icon Resources](#icon-resources)                                                                                                                    |
| GetDarkThemeLargeIconResourceName() | The resource to be used as the Large Icon when Inventor's Dark Theme is used. See [Icon Resources](#icon-resources)                                                                                              |
| GetSmallIconResourceName() | The resource to be used as the Small Icon for the button. See [Icon Resources](#icon-resources)                                                                                                                    |
| GetDarkThemeSmallIconResourceName() | The resource to be used as the Small Icon when Inventor's Dark Theme is used. See [Icon Resources](#icon-resources)                                                                                                                                                                |                                                                                                                                                                                                        

### Internal Naming

The NuGet package [Inventor.InternalNames](https://github.com/bretleasure/Inventor.InternalNames) is referenced in this template and contains all of the Internal Names for the Inventor Ribbon, RibbonTabs, and RibbonPanels. 

### Icon Resources
Button icons need to be .PNG files and be added to the project as embedded resources. Large icons should be 32px by 32px and small icons should be 16px by 16px.

## Optional Properties

| Name         | Default Value | Description |
|--------------| - | --- |
| UseLargeIcon | true | Whether the button will be displayed with a Large Icon |
| ShowText     | true | Whether the button's label will be displayed |
| Enabled      | true | Whether the button will be displayed |
| SequenceNumber | 0 | Used to control the order that the buttons are added (if creating multiple buttons). Buttons are ordered lowest to highest from Left to Right / Top to Bottom |

## Example

```csharp
internal class DefaultButton : InventorButton
{
    protected override void Execute(NameValueMap context, Inventor.Application inventor)
    {
        MessageBox.Show($"Current document name: {inventor.ActiveDocument.DisplayName}");
    }

    protected override string GetRibbonName() => InventorRibbons.Drawing;

    protected override string GetRibbonTabName() => DrawingRibbonTabs.PlaceViews;

    protected override string GetRibbonPanelName() => "AutodeskInventorAddin1";

    protected override string GetButtonName() => "DefaultButton";

    protected override string GetDescriptionText() => "Default Button Description";

    protected override string GetToolTipText() => "Click the Default Button";

    protected override string GetLargeIconResourceName() => "AutodeskInventorAddin1.Buttons.Assets.Default-Light.png";

    protected override string GetDarkThemeLargeIconResourceName() => "AutodeskInventorAddin1.Buttons.Assets.Default-Dark.png";

    protected override string GetSmallIconResourceName() => GetLargeIconResourceName();

    protected override string GetDarkThemeSmallIconResourceName() => GetDarkThemeLargeIconResourceName();
}
```


