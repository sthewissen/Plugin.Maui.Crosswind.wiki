Use these classes to control the look and feel of elements that support borders in .NET MAUI.

## Border color classes
> :warning: **This package is still in preview**: Defining custom colors for borders relies heavily on a pending pull request in the .NET MAUI repository, specifically [#27529 Border support](https://github.com/dotnet/maui/pull/27529). As a result, only the pre-defined border colors are available at this time.

When defining colors, we follow the standard conventions outlined in the [Colors](https://github.com/sthewissen/Plugin.Maui.Crosswind/wiki/Colors) section to ensure consistency and compatibility. You have the flexibility to use the default color palette provided, which includes a wide range of pre-defined colors, or you can customize and configure your own palette to better suit your specific needs. This allows for greater control over the visual design while maintaining adherence to established color handling practices. 

## Border radius classes
Adjust the corner radius of an element.  
| **Class**   | **Effect**                     |
|-------------|--------------------------------|
| `rounded-none`       | Sets the border radius to `0`.         |
| `rounded-full`       | Sets the border radius to `9999`.         |
| `rounded-sm`       | Sets the width to `2`.         |
| `rounded`       | Sets the width to `4`.        |
| `rounded-md`       | Sets the width to `6`.        |
| `rounded-lg`       | Sets the width to `8`.        |
| `rounded-xl`       | Sets the width to `12`.        |
| `rounded-2xl`       | Sets the width to `16`.        |
| `rounded-3xl`       | Sets the width to `24`.        |

## Border width classes
Define the width of borders with the same value for consistent sizing.  
| **Class**   | **Effect**                              |
|-------------|-----------------------------------------|
| `border-0`    | Sets the height and width to `0`.       |
| `border`      | Sets the height and width to `1`.       |
| `border-2`    | Sets the height and width to `2`.       |
| `border-4`    | Sets the height and width to `4`.      |
| `border-8`    | Sets the height and width to `8`.      |