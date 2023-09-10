This short section will go over how the wiki is written so it can be read and understood more clearly.

## Components

This is an example of how a component may be described, as well as a breakdown of what each part means:


**`class Graphica.Text(text, options)`**

Parameters:
* text: `string`
* options: 
```
{
  position?: InputPosition;
  color?: string;
  fontSize?: number;
  anchorY?: "top" | "middle" | "bottom";
  anchorX?: "left" | "center" | "right";
  weight?: fontWeight;
}
```

Methods:
* `setText(text: string): void`

## Types