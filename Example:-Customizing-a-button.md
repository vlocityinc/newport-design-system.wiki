In this short example we'll look at the steps to take a Newport button from looking like:

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/newport-brand-default-button.png|alt=Newport Design System Brand Button]]


to:

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/customised-newport-brand-default-button_png.png|alt=Customised Newport Design System Brand Button]]

### Prerequisites

Before starting please ensure you have followed the steps in [Installing Newport On Your Developer Machine](https://github.com/vlocityinc/newport-design-system/wiki/Installing-Newport-On-Your-Developer-Machine).

Kick off the preview tool and choose *buttons* in the top left dropdown and finally click on *.nds-button-brand* in the tree in the left column so we can see the blue branded button.

### Understanding the structure of files

The files for `button` are found in `ui/components/buttons`. In this folder you'll see 3 sub folders:

* `base` - Which contains the core css rules for all buttons
* `stateful` - This is what we call a variation and contains styles for the stateful variations of a button
* `tokens` - This is where a lot of the SCSS variables used to style buttons are defined.

If you expand the `tokens` folder you'll see several `yaml` files which define different variables for different aspects of a buttons styling:

* `border-color.yml`
* `border-radius.yml`
* `color.yml`
* `line-height.yml`
* `text-color.yml`

We can actually do a lot of our editing in these files to customize the style. So let's start with changing the border-radius to get rid of the rounded corners.

### Getting rid of the rounded corners

Open this file and you should see:


```
# Copyright (c) 2015-present, salesforce.com, inc. All rights reserved
# Licensed under BSD 3-Clause - see LICENSE.txt or git.io/sfdc-license

global:
  type: size
  category: radius
  cssProperties:
  - 'border*radius'
props:
  BUTTON_BORDER_RADIUS:
    value: .25rem
```

Simply change the last line's `value` to be `0`. Save the file and check out the preview tool:

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/customize-button-border-radius.png|alt=Changing border radius of button]]

You should see some nice square borders.

### Changing the blue color

Now we want to update the blue color to be our nicer pink. The rgb color value for our pink is `rgb(255, 170, 170)`.

This time open the `color.yml` file. The variable we want to edit is called `BUTTON_COLOR_BACKGROUND_BRAND_PRIMARY`. Right now it's value is `{!BLUE_BACKGROUND_PRIMARY}`. This isn't a valid color value so what is it? This is a variable whose value is defined somewhere else!

#### Design token variables

At this point it's worth taking a side journey to an important part of Newports structure. If you think about a company brand and design there is usually a well defined set of colors in a color palette and instead of hardcoding HEX or RGB color values all over the place we try to *lift* them to a more central location. This means it's easier to update the values in one place and re-use them. 

So... where is `BLUE_BACKGROUND_PRIMARY` defined? It's in the `design-tokens/salesforce-skin/aliases/color.yml` file. Newport is a fork of Salesforce Lightning Design System and some variables come from their defaults. If you open that file you'll see:

```
# Copyright (c) 2015-present, salesforce.com, inc. All rights reserved
# Licensed under BSD 3-Clause - see LICENSE.txt or git.io/sfdc-license

aliases:
  BLACK_PRIMARY: "#000000"
  BLACK_SECONDARY: "#131313"
  BLACK_BACKGROUND_PRIMARY: "#131313"
  BLACK_FOREGROUND_PRIMARY: "#000000"
  BLACK_BORDER_PRIMARY: "#000000"
  BLACK_TRANSPARENT_10: "rgba(0, 0, 0, 0.10)"
  BLACK_TRANSPARENT_20: "rgba(0, 0, 0, 0.20)"
  BLACK_TRANSPARENT_30: "rgba(0, 0, 0, 0.30)"
  BLACK_TRANSPARENT_40: "rgba(0, 0, 0, 0.40)"
  BLACK_TRANSPARENT_50: "rgba(0, 0, 0, 0.50)"
  BLACK_TRANSPARENT_60: "rgba(0, 0, 0, 0.60)"
  BLACK_TRANSPARENT_70: "rgba(0, 0, 0, 0.70)"
  BLACK_TRANSPARENT_80: "rgba(0, 0, 0, 0.80)"
  BLACK_TRANSPARENT_90: "rgba(0, 0, 0, 0.90)"

  WHITE_PRIMARY: "rgb(255, 255, 255)"
  WHITE_TRANSPARENT_10: "rgba(255, 255, 255, 0.10)"
  WHITE_TRANSPARENT_20: "rgba(255, 255, 255, 0.20)"
  WHITE_TRANSPARENT_30: "rgba(255, 255, 255, 0.30)"
  WHITE_TRANSPARENT_40: "rgba(255, 255, 255, 0.40)"
  WHITE_TRANSPARENT_50: "rgba(255, 255, 255, 0.50)"
  WHITE_TRANSPARENT_60: "rgba(255, 255, 255, 0.60)"
  WHITE_TRANSPARENT_70: "rgba(255, 255, 255, 0.70)"
  WHITE_TRANSPARENT_80: "rgba(255, 255, 255, 0.80)"
  WHITE_TRANSPARENT_90: "rgba(255, 255, 255, 0.90)"

  ## BLUE
  BLUE_PRIMARY: "#1589ee"
  BLUE_SECONDARY: "#005FB2"
  BLUE_TEXT_PRIMARY: "#0070D2"
  BLUE_TEXT_SECONDARY: "#005FB2"
  BLUE_BACKGROUND_PRIMARY: "#0070D2"
  BLUE_BACKGROUND_SECONDARY: "#005fb2"
  BLUE_BORDER_PRIMARY: "#0070D2"
  BLUE_BORDER_SECONDARY: "#005fb2"

  ## GRAY (for now)
  GRAY_BORDER_PRIMARY: "#D8DDE6"
```

Now we could edit the value of `BLUE_BACKGROUND_PRIMARY` to be our pink rgb value... but that doesn't make sense *pink is not BLUE*! In this situation it's better to start adding well defined color value names for your own colors. In addition it's better to not add to Salesforce's defaults. This is where we use `design-tokens/vlocity-newport-skin/aliases/color.yml` to provide a new set of colors. In this file you'll find our initial Newport customizations. So let's add a new value for our pink. I suggest the name `NEWPORT_PINK_BACKGROUND`, let's append:

```
    NEWPORT_PINK_BACKGROUND: "rgb(255, 170, 170)"
```

And now let's also update the `ui/components/buttons/tokens/color.yml` file to use our new variable. We need to do things:

1) import the `vlocity-newport-skin` into the `ui/components/buttons/tokens/color.yml`, so under the list of imports in that file add:

`- "../../../../design-tokens/vlocity-newport-skin/aliases/color.yml"`

2) Update the button background to use our new variable so change:

```
  BUTTON_COLOR_BACKGROUND_BRAND_PRIMARY:
    value: "{!BLUE_BACKGROUND_PRIMARY}"
```

to be:

```
  BUTTON_COLOR_BACKGROUND_BRAND_PRIMARY:
    value: "{!NEWPORT_PINK_BACKGROUND}"
```

Hit save and go to the previewer:

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/customize-button-background.png|alt=Changing background of button]]


### Changing the border-color

Now the last step for this example is to change that blue border to be the same as the background pink of the button. Can you guess which file defines the border color?

Yep you guessed it `ui/components/buttons/tokens/border-color.yml`

Now what do we need to do to change it to our pink? The property name is `BUTTON_COLOR_BORDER_BRAND_PRIMARY` and we simply need to do the two step process as before:


1) import the `vlocity-newport-skin` into the `ui/components/buttons/tokens/border-color.yml`, so under the list of imports in that file add:

`- "../../../../design-tokens/vlocity-newport-skin/aliases/color.yml"`

2) Update the button border to use our new variable so change:

```
  BUTTON_COLOR_BORDER_BRAND_PRIMARY:
    value: "{!BLUE_BACKGROUND_PRIMARY}"
```

to be:

```
  BUTTON_COLOR_BORDER_BRAND_PRIMARY:
    value: "{!NEWPORT_PINK_BACKGROUND}"
```

Save your changes and checkout the previewer:

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/customize-button-border-color.png|alt=Changing border color of a button]]

### Next steps...

As you've seen the steps are relatively simple. Nearly all the properties are controlled by the various token files in each component. You will come across some components or properties which are not. In that case you will need to edit the .scss file directly or any related mixin files, but most common properties are available in token files.

As a remaining exercise for you, hover over our beautiful salmon pink buttons... they're blue on hover! Now update the button to be a dark shade of pink on hover - try using `rgb(212, 106, 106)`.

