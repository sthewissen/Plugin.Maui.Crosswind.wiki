The visibility utilities in Crosswind provide simple classes to control the visibility and transparency of elements in your .NET MAUI application.

## Opacity classes
| Class | Effect |
|---|---|
|`opacity-0`| An opacity value of `0`. |
|`opacity-5`| An opacity value of `0.05`. |
|`opacity-10`| An opacity value of `0.1`. |
|`opacity-20`| An opacity value of `0.2`. |
|`opacity-25`| An opacity value of `0.25`. |
|`opacity-30`| An opacity value of `0.3`. |
|`opacity-40`| An opacity value of `0.4`. |
|`opacity-50`| An opacity value of `0.5`. |
|`opacity-60`| An opacity value of `0.6`. |
|`opacity-70`| An opacity value of `0.7`. |
|`opacity-75`| An opacity value of `0.75`. |
|`opacity-80`| An opacity value of `0.8`. |
|`opacity-90`| An opacity value of `0.9`. |
|`opacity-95`| An opacity value of `0.95`. |
|`opacity-100`| An opacity value of `1`. |

*Example Usage:*
```xml
<!-- Almost Hidden Label -->
<Label Text="This text is almost hidden" StyleClass="opacity-5" />

<!-- Almost Entirely Visible Button -->
<Button Text="I am almost visible" StyleClass="opacity-90" />
```

## Visibility classes
| Class | Effect |
|---|---|
|`hidden`| Hides the element (`IsVisible = False`). The element is not visible.|
|`block`| Shows the element (`IsVisible = True`). The element is visible and occupies layout space.|

*Example Usage:*
```xml
<!-- Hidden Label -->
<Label Text="This text is hidden" StyleClass="hidden" />

<!-- Visible Button -->
<Button Text="I am visible" StyleClass="block" />
```