---
title: Description location
layout: default
parent: Input and description
description: Place descriptions in a consistent location, preferably between the label and the text form field.
nav_order: 4
---

# Place descriptions between label and form field

<div markdown="block" class="callout callout-info">
Note: this is best practice and not a WCAG requirement. 
</div>

Users read from the top down in a form. Place descriptions in a consistent location, preferably between the label and the text form field. Then information appears after the label at a logical point in the reading order.

This also reduces the chance of the information overlapping with browser and browser toolbar popups. For more information and user research, read the article [Avoid Messages Under Fields](https://adrianroselli.com/2017/01/avoid-messages-under-fields.html) by Adrian Roselli.

For checkboxes and radio button groups, place the description between the legend and form fields.
This is explained on the page about [Descriptions in fieldsets]({{site.baseurl}}/docs/topics/forms/fieldsets/fieldset-descriptions/).

Also check the [description decision tree]({{site.baseurl}}/docs/topics/forms/descriptions/) about how to handle more complex descriptions.

## Examples

<div markdown="block" class="callout callout-tip">
Place descriptions in a consistent location, preferably between the label and the form field.
</div>

```html
<label for="new-password">New password</label>
<p id="description-new-password">
    Choose a password of at least 8 characters long.
</p>
<input
        id="new-password"
        type="password"
        name="new-password"
        aria-describedby="description-new-password"
        autocomplete="new-password"
/>
```

<div markdown="block" class="callout callout-tip">
Place all descriptions, including error messages, in a consistent location, preferably between the label and the form field.
</div>

```html
<label for="name">New password</label>
<div id="description-new-password">
    Choose a password of at least 8 characters long.
</div>
<div id="error-password">
    Your chosen password is too short.
</div>
<input
        id="new-password"
        type="password"
        name="new-password"
        aria-describedby="description-new-password error-password"
        autocomplete="new-password"
/>
```


<div markdown="block" class="callout callout-warning">
Avoid placing the description below the form field.
</div>

```html
<!-- do not copy, this is not user-friendly -->
<label for="new-password">New password</label>
<input
        id="new-password"
        type="password"
        name="new-password"
        aria-describedby="description-new-password"
        autocomplete="new-password"
/>
<p id="description-new-password">
    Choose a password of at least 8 characters long.
</p>
```


<div markdown="block" class="callout callout-warning">
Do not place a description above the form field and an error message below it. Be consistent in the location of descriptions.
</div>

```html
<!-- do not copy, this is not user-friendly -->
<label for="name">New password</label>
<div id="description-new-password">
    Choose a password of at least 8 characters long.
</div>
<input
        id="new-password"
        type="password"
        name="new-password"
        aria-describedby="description-new-password error-password"
        autocomplete="new-password"
/>

<div id="error-password">
    Your chosen password is too short.
</div>
```

## Setting the description location in WordPress Plugins

### Gravity Forms

Use the "Form Layout" settings on the Form Settings screen:

- Label Placement: Top aligned
- Description Placement: Above inputs
- Validation Message Placement: Above inputs
- Sub-Label Placement: Above inputs

<figure>
    <img src="{{site.baseurl}}/assets/images/form-settings-page-layout-gravity-forms.png" alt="">
    <figcaption>Screenshot Form Settings in Gravity Forms version 2.9.20 .</figcaption>
</figure>

Read more on: [Gravity Forms Accessibility Guide for Content Providers](https://docs.gravityforms.com/accessibility-for-content-providers/#h-form-settings).

### Other form plugins

<div markdown="block" class="callout callout-info">
We'd like to invite people familiar with other plugins to add instructions for those plugins.
Please [contact us]({{site.baseurl}}/docs/about/contact/) if you want to help us with additional content.
</div>

## Resources

- NL Design System [Guidelines for web forms (Dutch content)](https://nldesignsystem.nl/richtlijnen/formulieren/).
