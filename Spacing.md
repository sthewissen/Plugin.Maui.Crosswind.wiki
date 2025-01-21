The spacing utilities in Crosswind offer a consistent way to apply spacing in or around elements in your .NET MAUI application adhering to a 4-point grid system, ideal for your mobile apps.

## Margin classes
Margin classes provide spacing around an element on all sides. The values are defined using a scale ranging from 0 to 8, with each step representing an increment of `4dp`.

| Class | Effect |
|---|---|
|`m-0`| A value of `0` on all sides |
|`m-1`| A value of `4` on all sides |
|`m-2`| A value of `8` on all sides |
|`m-3`| A value of `12` on all sides |
|`m-4`| A value of `16` on all sides |
|`m-5`| A value of `20` on all sides |
|`m-6`| A value of `24` on all sides |
|`m-7`| A value of `28` on all sides |
|`m-8`| A value of `32` on all sides |

*Example usage:*
```xml
<!-- No margin -->
<Label Text="No margin" StyleClass="m-0" />

<!-- Small margin -->
<Button Text="Small margin" StyleClass="m-2" />

<!-- Large margin -->
<Entry Placeholder="Large margin" StyleClass="m-8" />
```

## Directional margin classes
Directional margin classes provide spacing around an element on specific sides. The values are defined using a scale ranging from 0 to 8, with each step representing an increment of `4dp`. You can combine these with one another.

| Class | Effect |
|---|---|
|`mx-0`| A value of `0` on the left and right |
|`mx-1`| A value of `4` on the left and right |
|`mx-2`| A value of `8` on the left and right |
|`mx-3`| A value of `12` on the left and right |
|`mx-4`| A value of `16` on the left and right |
|`mx-5`| A value of `20` on the left and right |
|`mx-6`| A value of `24` on the left and right |
|`mx-7`| A value of `28` on the left and right |
|`mx-8`| A value of `32` on the left and right |
|`my-0`| A value of `0` on the top and bottom |
|`my-1`| A value of `4` on the top and bottom |
|`my-2`| A value of `8` on the top and bottom |
|`my-3`| A value of `12` on the top and bottom |
|`my-4`| A value of `16` on the top and bottom |
|`my-5`| A value of `20` on the top and bottom |
|`my-6`| A value of `24` on the top and bottom |
|`my-7`| A value of `28` on the top and bottom |
|`my-8`| A value of `32` on the top and bottom |
|`ml-0`| A value of `0` on the left side |
|`ml-1`| A value of `4` on the left side |
|`ml-2`| A value of `8` on the left side |
|`ml-3`| A value of `12` on the left side |
|`ml-4`| A value of `16` on the left side |
|`ml-5`| A value of `20` on the left side |
|`ml-6`| A value of `24` on the left side |
|`ml-7`| A value of `28` on the left side |
|`ml-8`| A value of `32` on the left side |
|`mr-0`| A value of `0` on the right side |
|`mr-1`| A value of `4` on the right side |
|`mr-2`| A value of `8` on the right side |
|`mr-3`| A value of `12` on the right side |
|`mr-4`| A value of `16` on the right side |
|`mr-5`| A value of `20` on the right side |
|`mr-6`| A value of `24` on the right side |
|`mr-7`| A value of `28` on the right side |
|`mr-8`| A value of `32` on the right side |
|`mt-0`| A value of `0` on the top side |
|`mt-1`| A value of `4` on the top side |
|`mt-2`| A value of `8` on the top side |
|`mt-3`| A value of `12` on the top side |
|`mt-4`| A value of `16` on the top side |
|`mt-5`| A value of `20` on the top side |
|`mt-6`| A value of `24` on the top side |
|`mt-7`| A value of `28` on the top side |
|`mt-8`| A value of `32` on the top side |
|`mb-0`| A value of `0` on the bottom side |
|`mb-1`| A value of `4` on the bottom side |
|`mb-2`| A value of `8` on the bottom side |
|`mb-3`| A value of `12` on the bottom side |
|`mb-4`| A value of `16` on the bottom side |
|`mb-5`| A value of `20` on the bottom side |
|`mb-6`| A value of `24` on the bottom side |
|`mb-7`| A value of `28` on the bottom side |
|`mb-8`| A value of `32` on the bottom side |

*Example usage:*
```xml
<!-- Horizontal margin -->
<Label Text="Horizontal margin" StyleClass="mx-4" />

<!-- Vertical margin -->
<Button Text="Top margin" StyleClass="mt-2" />
```

## Padding classes
Padding classes provide spacing around an element on all sides. The values are defined using a scale ranging from 0 to 8, with each step representing an increment of `4dp`.

| Class | Effect |
|---|---|
|`p-0`| A value of `0` on all sides |
|`p-1`| A value of `4` on all sides |
|`p-2`| A value of `8` on all sides |
|`p-3`| A value of `12` on all sides |
|`p-4`| A value of `16` on all sides |
|`p-5`| A value of `20` on all sides |
|`p-6`| A value of `24` on all sides |
|`p-7`| A value of `28` on all sides |
|`p-8`| A value of `32` on all sides |

*Example usage:*
```xml
<!-- No padding -->
<Label Text="No padding" StyleClass="p-0" />

<!-- Small padding -->
<Button Text="Small padding" StyleClass="p-2" />

<!-- Large padding -->
<Entry Placeholder="Large padding" StyleClass="p-8" />
```

## Directional padding classes
Directional padding classes provide spacing within an element on specific sides. The values are defined using a scale ranging from 0 to 8, with each step representing an increment of `4dp`. You can combine these with one another.

| Class | Effect |
|---|---|
|`px-0`| A value of `0` on the left and right |
|`px-1`| A value of `4` on the left and right |
|`px-2`| A value of `8` on the left and right |
|`px-3`| A value of `12` on the left and right |
|`px-4`| A value of `16` on the left and right |
|`px-5`| A value of `20` on the left and right |
|`px-6`| A value of `24` on the left and right |
|`px-7`| A value of `28` on the left and right |
|`px-8`| A value of `32` on the left and right |
|`py-0`| A value of `0` on the top and bottom |
|`py-1`| A value of `4` on the top and bottom |
|`py-2`| A value of `8` on the top and bottom |
|`py-3`| A value of `12` on the top and bottom |
|`py-4`| A value of `16` on the top and bottom |
|`py-5`| A value of `20` on the top and bottom |
|`py-6`| A value of `24` on the top and bottom |
|`py-7`| A value of `28` on the top and bottom |
|`py-8`| A value of `32` on the top and bottom |
|`pl-0`| A value of `0` on the left side |
|`pl-1`| A value of `4` on the left side |
|`pl-2`| A value of `8` on the left side |
|`pl-3`| A value of `12` on the left side |
|`pl-4`| A value of `16` on the left side |
|`pl-5`| A value of `20` on the left side |
|`pl-6`| A value of `24` on the left side |
|`pl-7`| A value of `28` on the left side |
|`pl-8`| A value of `32` on the left side |
|`pr-0`| A value of `0` on the right side |
|`pr-1`| A value of `4` on the right side |
|`pr-2`| A value of `8` on the right side |
|`pr-3`| A value of `12` on the right side |
|`pr-4`| A value of `16` on the right side |
|`pr-5`| A value of `20` on the right side |
|`pr-6`| A value of `24` on the right side |
|`pr-7`| A value of `28` on the right side |
|`pr-8`| A value of `32` on the right side |
|`pt-0`| A value of `0` on the top side |
|`pt-1`| A value of `4` on the top side |
|`pt-2`| A value of `8` on the top side |
|`pt-3`| A value of `12` on the top side |
|`pt-4`| A value of `16` on the top side |
|`pt-5`| A value of `20` on the top side |
|`pt-6`| A value of `24` on the top side |
|`pt-7`| A value of `28` on the top side |
|`pt-8`| A value of `32` on the top side |
|`pb-0`| A value of `0` on the bottom side |
|`pb-1`| A value of `4` on the bottom side |
|`pb-2`| A value of `8` on the bottom side |
|`pb-3`| A value of `12` on the bottom side |
|`pb-4`| A value of `16` on the bottom side |
|`pb-5`| A value of `20` on the bottom side |
|`pb-6`| A value of `24` on the bottom side |
|`pb-7`| A value of `28` on the bottom side |
|`pb-8`| A value of `32` on the bottom side |

*Example usage:*
```xml
<!-- Horizontal padding -->
<Label Text="Horizontal padding" StyleClass="px-4" />

<!-- Vertical padding -->
<Button Text="Horizontal and vertical padding" StyleClass="py-2 px-4" />
```

## Gap classes
Gap classes provide spacing between the parts of an element on specific sides. The values are defined using a scale ranging from 0 to 8, with each step representing an increment of `4dp`. 
You can combine these with one another. These can be used to set `ColumnSpacing` and `RowSpacing` on a `Grid` or to set `Spacing` on the `HorizontalStackLayout` and `VerticalStackLayout`.

| Class | Effect                                   |
|---|------------------------------------------|
|`gap-0`| A value of `0` horizontally and vertically |
|`gap-1`| A value of `4` horizontally and vertically |
|`gap-2`| A value of `8` horizontally and vertically |
|`gap-3`| A value of `12` horizontally and vertically |
|`gap-4`| A value of `16` horizontally and vertically |
|`gap-5`| A value of `20` horizontally and vertically |
|`gap-6`| A value of `24` horizontally and vertically            |
|`gap-7`| A value of `28` horizontally and vertically            |
|`gap-8`| A value of `32` horizontally and vertically            |
|`gap-x-0`| A value of `0` horizontally              |
|`gap-x-1`| A value of `4` horizontally              |
|`gap-x-2`| A value of `8` horizontally              |
|`gap-x-3`| A value of `12` horizontally             |
|`gap-x-4`| A value of `16` horizontally             |
|`gap-x-5`| A value of `20` horizontally             |
|`gap-x-6`| A value of `24` horizontally             |
|`gap-x-7`| A value of `28` horizontally             |
|`gap-x-8`| A value of `32` horizontally             |
|`gap-y-0`| A value of `0` vertically                |
|`gap-y-1`| A value of `4` vertically                |
|`gap-y-2`| A value of `8` vertically                |
|`gap-y-3`| A value of `12` vertically               |
|`gap-y-4`| A value of `16` vertically               |
|`gap-y-5`| A value of `20` vertically               |
|`gap-y-6`| A value of `24` vertically               |
|`gap-y-7`| A value of `28` vertically               |
|`gap-y-8`| A value of `32` vertically               |

*Example usage:*
```xml
<VerticalStackLayout StyleClass="gap-1">
   <Label StyleClass="text-red-500" Text="You have a new message!" />
</VerticalStackLayout>
```