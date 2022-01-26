# Item Configuration

Configuring items is patr of the overall configuration. To see more on that go to [Configuration File](https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM/wiki/Configuration-File)

Items are defined as JSON objects within a questionnaire definitons `items` array. All items share the following common keys:

* `item`: The item's name. This is used to identify the item in the response file. This name is never shown to the participant, so using shortcodes is ok.
* `prompt`: Each item has an instruction text defined by this key.
* `type`: This defines the items type, and what other keys are expected. The available item types are Likert scale, visual analogue scale, numeric, options, and text. See below for detailed explanations of the individual item types.

## Likert Scale

This is a discrete scale of a small number of steps between two end points. The end points can have text labels. The scale's heigt and total width are fixed, with the width of individual points beind calculated by equally dividing the total width. Therefore individual points on a scale with a lower number of points are easier to select, as they are larger. We do not recommend to go beyond a 7-point scale, as the individual points become too small to reliably select. When logged, the leftmost point is indicated by a 1, the second by a 2, and so on.

A Likert Scale item is defined by setting `"type": "likert"`. The following additional keys are used to define a Likert scale type item:

* `res`: The resolution of the scale, i.e., number of points.
* `l_lab`: The label of the left scale end.
* `r_lab`: The label of the right scale end.

## Visual Analogue Scale (VAS)

This item gives a continous response option realized by a slider. It can have labels at either scale end. The scale goes from 0 on the left end to 100 on the right end, making it a 101-step scale (however, these steps are technically not equidistant, as the whole scale is around 220 pixels wide).

A VAS type item is defined by setting `"type": "likert"`. The following additional keys are used to define a VAS type item:

* `l_lab`: The label of the left scale end.
* `r_lab`: The label of the right scale end.

## Numeric

Description coming soon

## Options

Description coming soon

## Text

A text item is a pseudo-item without any response options. It can be used to display a larger amount of text, e.g., as instruction text for the following items. Text items are omitted in the response file.

To define an item as text item, set `"type": "text"`. A text item definition has no further keys.