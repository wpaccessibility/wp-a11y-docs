---
title: Placeholders
layout: default
parent: Input and label
description: The placeholder represents a short hint to inform the user on how to fill out a form field.
nav_order: 3
---

# Placeholders in form fields

For all users to understand how to fill out a form, the **labels** should be connected to form control.

The **placeholder** represents a short hint (a word or short phrase) to inform the user on _what_ to fill out a form field. A hint could be a sample value or a brief description of the expected format.

A screen reader announces first the label and then the placeholder.

## Disadvantage of only using a placeholder
Only using a placeholder (without a connected label) has some disadvantages:
- the form field doesn't have a proper accessible name.
- the placeholder text may become unreadable when a user zooms in and the text becomes too large for the input field.
- the placeholder text disappears when the user starts typing in the form field or when the field is filled out with autocomplete.

For a longer hint or other advisory text, place the text close to the form field.
In this case, use a [description]({{site.baseurl}}/docs/topics/forms/descriptions/).

## Basic HTML example for a placeholder

<label for="search2">Search for a product:</label>  
<input type="search" id="search2" name="s" placeholder="For example: apples">

```html
<label for="search">Search for a product:</label>
<input type="search" id="search" name="s" placeholder="For example: apples">
```

<div class="callout callout-tip">
<p>
<strong>Note:</strong> Sufficient color contrast guidelines for text against the background also apply to placeholders. The topic <a href="{{site.baseurl}}/docs/topics/design/color/color-contrast-text/">Color contrast of text against its background</a> tells you more about this.
</p>
</div>

## Resources

{: .resource-h3}
### WCAG Success Criteria for placeholders

- [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG22/quickref/#info-and-relationships) (Level A).
- [1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/quickref/#contrast-minimum) (Level AA).
- [2.4.6 Headings and labels](https://www.w3.org/WAI/WCAG22/quickref/#headings-and-labels) (Level AA).
- [3.3.2 Labels or instructions](https://www.w3.org/WAI/WCAG22/quickref/#labels-or-instructions) (Level A).
- [4.1.2 Name, role, value](https://www.w3.org/WAI/WCAG22/quickref/#labels-or-instructions) (Level A).

{: .resource-h3}
### Related pages in this documentation

- [Accessible name]({{site.baseurl}}/docs/topics/code/accessible-name/) in Standards and best practice, Frontend code.
- [Color contrast of text against its background]({{site.baseurl}}/docs/topics/design/color/color-contrast-text/) in Standards and best practice, Design and user experience.
- [Controls with accessible names, roles, and states]({{site.baseurl}}/docs/accessibility-ready/theme-guidelines/controls-with-accessible-names/) in the Theme guidelines for the WordPress accessibility-ready program.
- [Labeled form fields]({{site.baseurl}}/docs/accessibility-ready/theme-guidelines/labeled-form-fields/) in the Theme guidelines for the WordPress accessibility-ready program.

{: .resource-h3}
### Other resources

- [Placeholders](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/placeholder) by MDN.
- [Guidelines for web forms (Dutch content)](https://nldesignsystem.nl/richtlijnen/formulieren/) by the NL Design System. 

