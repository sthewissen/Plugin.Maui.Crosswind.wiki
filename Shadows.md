Use these classes to control the look and feel of shadows in .NET MAUI.

## Shadow color classes
> :warning: **This package is still in preview**: Defining custom colors for shadows is not possible at this time. It will require future changes to how .NET MAUI CSS works.

When defining colors, we follow the standard conventions outlined in the [Colors](https://github.com/sthewissen/Plugin.Maui.Crosswind/wiki/Colors) section to ensure consistency and compatibility. You have the flexibility to use the default color palette provided, which includes a wide range of pre-defined colors, or you can customize and configure your own palette to better suit your specific needs. This allows for greater control over the visual design while maintaining adherence to established color handling practices.

## Shadow classes
> :warning: **This package is still in preview**: Defining shadows through Crosswind relies heavily on a pending pull request in the .NET MAUI repository, specifically [#27180 Shadow support](https://github.com/dotnet/maui/pull/27180). As a result, the following classes are currently not functional yet.

Adjust the shadow of an element.
  
| **Class**   | **Effect**                     |
|-------------|--------------------------------|
| `shadow-sm`       | Sets the shadow to `-maui-shadow: 0 1 2 rgba(0, 0, 0, 0.05)` |
| `shadow`       | Sets the shadow to `-maui-shadow: 0 1 3 rgba(0, 0, 0, 0.1)`.         |
| `shadow-md`       | Sets the shadow to `-maui-shadow: 0 4 6 rgba(0, 0, 0, 0.1)`.        |
| `shadow-lg`       | Sets the shadow to `-maui-shadow: 0 10 15 rgba(0, 0, 0, 0.1)`.        |
| `shadow-xl`       | Sets the shadow to `-maui-shadow: 0 20 25 rgba(0, 0, 0, 0.1)`.        |
| `shadow-2xl`       | Sets the shadow to `-maui-shadow: 0 25 50 rgba(0, 0, 0, 0.1)`.       |