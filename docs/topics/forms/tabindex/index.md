---
title: No positive tabindex
layout: default
parent:  Web forms
nav_order: 7
description: When accessing and filling out and submitting a form, the keyboard focus should be predictable and visible.
---

# Avoid using a positive tabindex on a form field

A common pattern is to give the first input field in a form a `tabindex="1"`. Easy for sighted mouse users, they can start filling out the form right away.

But the main disadvantage for keyboard users is, that a positive tabindex hijacks the natural tab order of a page. Maybe they don't want to fill out the form, but access the top menu. Don't make decisions for your user.

Avoid using a positive tabindex in your forms, and leave the natural tab order of a web page intact. Learn more about keyboard focus in the section about [Focus handling]({{site.baseurl}}/docs/topics/code/focus-handling).

## Examples

<div class="callout callout-warning">
<p><strong>Don't:</strong> add a positive tabindex to a form field.</p>

```html
<!-- do not copy, this is not keyboard user-friendly -->
<label for="first-name">First name</label>
<input id="first-name" tabindex="1" autocomplete="given-name">
```
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> leave to natural tab order of a web page intact.</p>

```html
<label for="first-name">First name</label>
<input id="first-name" autocomplete="given-name">
```
</div>

## Resources

{: .resource-h3}
### WCAG Success Criteria for focus order

Accessible focus management in web forms is necessary to meet the WCAG success criterion: [2.4.3 Focus Order](https://www.w3.org/WAI/WCAG22/quickref/#focus-order) (Level A).

{: .resource-h3}
### Related pages in this documentation

- [Keyboard navigation support]({{site.baseurl}}/docs/accessibility-ready/theme-guidelines/keyboard-navigation-support/) in the Theme guidelines for the WordPress accessibility-ready program. 
- [Focus handling]({{site.baseurl}}/docs/topics/code/focus-handling) in Standards and best practice, Frontend code. 
