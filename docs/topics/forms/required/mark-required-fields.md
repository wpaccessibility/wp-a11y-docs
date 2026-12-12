---
title: Mark required form fields
layout: default
parent: Required fields
nav_order: 2
description: Clearly indicate to the user if a form field is required.
---

# Option 1: Marking only the required form fields

Clearly indicate to the user whether a form field is required. Inform the user above the form how the fields are marked.

If you choose to mark the required field, include  the text '(required)', or an equivalent, in the label for required fields.

A required field indicator can be:
- The text '(required)'.
- An asterisk (\*). If you use an asterisk, explain this above the form. An asterisk on the form field alone is not sufficient; not everyone has this prior knowledge.

## Example

<figure>
    <img src="{{site.baseurl}}/assets/images/mark-required-form-fields.png" alt="Screenshot form indicating required fields">
    <figcaption>
    In this screenshot: Above the form the text: "*" indicates required fields.
    This information is also in the label text: Your name *.
    </figcaption>
</figure>

<div class="callout callout-alert">
<p>
<strong>Note for developers</strong>: screen readers have specific needs for discovering required fields. Read <a href="{{site.baseurl}}/docs/topics/forms/required/required-screen-readers/">Mark if a form field is required for screen readers</a> about how to do this.
</p>
</div>

## Resources

{: .resource-h3}
### WCAG Success Criteria for required fields

By indicating required fields, you meet WCAG success criterion [3.3.2 Labels or Instructions (Level A)](https://www.w3.org/WAI/WCAG22/quickref/#labels-or-instructions).

{: .resource-h3}
### Related pages in this documentation

- [Option 2: Marking only the optional form fields]({{site.baseurl}}/docs/topics/forms/required/mark-optional-fields/) in Standards and best practice, Web forms.
- [Indicate required fields for screen readers]({{site.baseurl}}/docs/topics/forms/required/required-screen-readers/) in Standards and best practice, Web forms.

{: .resource-h3}
### Indication of required fields in WordPress form plugins

Gravity Forms adds the possibility to select "Required" with each form field. In the form settings you can choose the type of Required Field Indicator. The explanation of this indicator is added automatically above the form.

<div class="callout callout-info">
<p>
<strong>Help wanted:</strong> We want to invite people familiar with form plugins to help us add instructions for WordPress form plugins, including options, settings, and screenshots.
Please <a href="{{site.baseurl}}/docs/about/contact/">contact us</a> if you want to help us with this additional content.
</p>
</div>

{: .resource-h3}
### Other resources

- [Guidelines for web forms (Dutch content)](https://nldesignsystem.nl/richtlijnen/formulieren/) by the NL Design System.
- [Optimizing Form Design: Marking Required and Optional Fields in a Better Way](https://uxdworld.com/form-design-required-and-optional-fields/) by Faizan Ahmed on UX Design World.
