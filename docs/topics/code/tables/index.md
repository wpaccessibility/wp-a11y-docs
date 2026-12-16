---
title: Tables in code
layout: default
parent: Frontend code
description: How to create data tables in front-end development.
has_video: true
nav_order: 5
contributors:
  - Rian Rietveld
  - Joe Dolson
---

# Tables in front-end development

Tables are the recommended way to display tabular data. Tabular data is any data best navigated in two dimensions: where there are relationships both vertically along columns and horizontally in rows. Tables are not intended for layout, however, and can make non-tabular content considerably harder to navigate.

Well-coded tables are important for screen reader users, so they can read, navigate, and understand the data.

This short video lets you listen to a screen reader announcing the information in a simple but well-structured table:
<video data-able-player data-youtube-nocookie="true" data-youtube-id="HRubrn1T3xU" data-heading-level="0"></video>
[Watch the video "A table announced in VoiceOver" on YouTube](https://www.youtube.com/watch?v=HRubrn1T3xU).

<div class="callout callout-info">
<p>
How to add tables in WordPress content is addressed in the “Content and Images” section <a href="{{site.baseurl}}/docs/topics/content/tables/">Tables in the content</a>.
</p>
</div>

## The basics

### Use an HTML table
Make sure you use an HTML `<table>`. Creating a pseudo-table for data by using `div` or `li` elements and CSS will make the data much harder to understand for a screen reader user. The page [HTML table element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table) on MDN explains in detail how to set up an HTML table.

### Name the table

The `<caption>` describes the purpose of the table. It is read out by screen readers and gives the table its [accessible name]({{site.baseurl}}/docs/topics/code/accessible-name/). If you must, you can hide a caption visually with CSS like the [.screen-reader-text class]({{site.baseurl}}/docs/topics/code/screen-reader-text/).

If a caption is not possible, add a heading just above the table with a heading level that fits within the [heading structure]({{site.baseurl}}/docs/topics/content/headings/) of the page.

<div class="callout callout-alert">
<p>
<strong>Beware:</strong> Using <code>summary</code> in a table is deprecated in HTML5 and should no longer be used.
</p>
</div>

### Use table headers

Use table headers to describe the columns and rows.  Header cells must be marked up with `<th>`, and data cells with `<td>`. For more complex tables, you may need the `thead`, `colgroup` and `rowgroup`, elements and the  `scope`, `id`, and `headers` attributes.

The W3C published an excellent tutorial for more complex tables on [how to write tables](https://www.w3.org/WAI/tutorials/tables/) at WAI/tutorials.

<div class="callout callout-info">
<p>
<strong>Note:</strong> The rule of thumb is "the simpler, the better." If your table is going to be very complex, consider splitting it up into more tables or find a different way to organize your data. It will probably also be easier to read for all users.
</p>
</div>

## Examples

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> use a table purely for layout. Using a table only for layout and not for displaying data makes the content hard to understand for screen reader user, because unrelated information about the table structure is also announced. 
</p>
</div>

```html
// Incorrect: don’t use a table for layout only, for example, in forms.
<table>
    <tr>
        <td><label for="blogname">Site Title</label></th>
        <td><input name="blogname" type="text" id="blogname" value="" /></td>
    </tr>
[...etc…]
</table>
```

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> use <code>div</code>s and CSS only to show tabular information. This way the HTML doesn't give any semantic information to screen reader users about how the data is structured. This relates to the WCAG success criterion <a href="https://www.w3.org/WAI/WCAG22/quickref/#info-and-relationships">1.3.1 Info and Relationships</a>.
</p>
</div>

```html
// Incorrect: don’t use meaningless divs to display meaningful data.
<div>
    <div class=”row”>The cities of WordCamp Europe</div>
    <div class=”row”>
        <div class=”cell1”><strong>Year</strong></div>
        <div class=”cell2”><strong>City</strong></div>
    </div>
    <div class=”row”>
        <div class=”cell1”>2017</div>
        <div class=”cell2”>Paris</div>
    </div>
    <div class=”row”>
        <div class=”cell1”>2018</div>
        <div class=”cell2”>Belgrade</div>
    </div>
</div>
```

<div class="callout callout-tip">
<p>
<strong>Do:</strong> use an HTML table with table headers and table calls to show tabular information. With a caption to give the table its accessible name.
</p>
</div>

```html
// A data table in its most basic form.
<table>
    <caption>The cities of WordCamp Europe</caption>
    <tr>
        <th>Year</th>
        <th>City</th>
    </tr>
    <tr>
        <td>2017</td>
        <td>Paris</td>
    </tr>
    <tr>
        <td>2018</td>
        <td>Belgrade</td>
    </tr>
</table>
```

### Can we use role="presentation"?

Yes, you can use the ARIA attribute `role="presentation"` or `role="none"` to tell a screen reader user that this is not a data table and let it read out like it is text. [ARIA: presentation role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role) on MDN gives more information.

<div class="callout callout-info">
<p>
<strong>Note:</strong> removing the semantics from an HTML table can be done, but <a href="https://www.w3.org/TR/using-aria/#rule1">don’t use ARIA to fix broken HTML</a>. It’s a hack this way, not best practice. Use CSS instead for content layout. Adding the presentation role can be useful as a quick fix for legacy code, but not for new work.
</p>
</div>

## The Table block in WordPress

The [Table block in the WordPress Admin](https://wordpress.org/documentation/article/table-block/) is, at the moment, limited to table headings at the top and rows for the data below. 

Work is currently underway to improve and enhance the table block in the WordPress Admin. You can follow this in the GitHub [issues labeled Block Table](https://github.com/WordPress/gutenberg/issues?q=state%3Aopen%20label%3A%22%5BBlock%5D%20Table%22). There are plans for expanding the capabilities of the table block, assistance is welcome in making this happen.

## Resources

{: .resource-h3}
### Related WCAG success criteria for tables

- [1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/quickref/#info-and-relationships) (Level A).
- [1.3.2 Meaningful Sequence](https://www.w3.org/WAI/WCAG22/quickref/#meaningful-sequence) (Level A).

{: .resource-h3}
### Related pages in this documentation

- [Tables in the content]({{site.baseurl}}/docs/topics/content/tables/) in Standards and best practice, Content and images.
- [Semantic HTML]({{site.baseurl}}/docs/topics/code/tables/) in Standards and best practice, Frontend code.
- [Accessible name]({{site.baseurl}}/docs/topics/code/accessible-name/) in Standards and best practice, Frontend code.

{: .resource-h3}
### Other resources

- [Table element reference](https://developer.mozilla.org/en/docs/Web/HTML/Element/table) on developer.mozilla.org
- [How to write tables](https://www.w3.org/WAI/tutorials/tables/) for the W3C is at WAI/tutorials.
- [Creating Accessible Tables](http://webaim.org/techniques/tables/) on WebAIM.
- [It’s OK to use tables](http://adrianroselli.com/2012/07/its-ok-to-use-tables.html) by Adrian Roselli.

Tables can be challenging to make **responsive**. There are ways to do it while retaining accessibility:

- [Accessible Front-End Patterns For Responsive Tables](https://www.smashingmagazine.com/2022/12/accessible-front-end-patterns-responsive-tables-part1/), by Adrian Bece on Smashing Magazine.
- [A Responsive Accessible Table](https://adrianroselli.com/2017/11/a-responsive-accessible-table.html), by Adrian Roselli.
- [Responsive Tables for Humans, Web Crawlers, and Screen Readers](https://manu.ninja/responsive-tables-for-humans-web-crawlers-and-screen-readers) by Manuel Timelthaler.
