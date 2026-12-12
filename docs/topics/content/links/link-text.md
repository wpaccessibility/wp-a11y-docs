---
title: Meaningful link text
layout: default
parent: Links
description: A link text should describe the resource that it links to.
nav_order: 2
contributors:
  - Joe Dolson
  - Rian Rietveld
---

# Write meaningful link text

<div class="callout callout-tip"><p><strong>Rule of thumb:</strong> a link text should describe the resource that it links to, so that when the text is read out of context the user will still know what to expect. A link is a promise, not a surprise.</p>
</p>
</div>

Link text should stand on its own. Some assistive software scans a page for links and presents them to the user as a simple list. In these situations, all the links will be read out of context. So it is important the text used in a link is descriptive and meaningful.

It also makes your text easier to scan visually, so that sighted users can more quickly find the information they’re looking for.

<figure>
<img src="{{site.baseurl}}/assets/images/vo-rotor-links.png" alt="">
<figcaption>Descriptive, meaningful link text in the Apple VoiceOver link list.</figcaption>
</figure>

Saar Twito comprehensively explains the concept of good link text in [Descriptive Link Text: The Art of Clear Digital Signposting](https://www.greadme.com/blog/accessibility/how-to-write-descriptive-link-text-complete-guide).

## Make links texts descriptive

Avoid meaningless link text like: "click here", "download", "info", "more", "here", "this" or other similarly empty phrases.

With these types of links, users have to read the whole sentence to understand the purpose of the link. This makes your content less browsable, and harder to engage with. Screen reader users cannot navigate by links, because those links are not useful without additional context.

<figure>
<img src="{{site.baseurl}}/assets/images/incorrect-links.png" alt="">
<figcaption>Useless, non-descriptive link text in the Apple VoiceOver link list.</figcaption>
</figure>

<div class="callout callout-warning">
<p><strong>Don't:</strong> write poor quality (non-descriptive) link text:        
If you are interested in our work, <a href=#dummy-link)">click here</a> to subscribe to our newsletter. You can <a href=#dummy-link)">download</a> the manual of the espresso machine, or contact us for more <a href=#dummy-link)">info</a>.</p>
</div>

<div class="callout callout-tip">
<p><strong>Do:</strong> write helpful (descriptive) link text:  
<a href=#dummy-link)">Subscribe to our newsletter</a> if you are interested in our work. You can download the [<a href=#dummy-link)">manual as a PDF</a> of the espresso machine, or <a href=#dummy-link)">contact us</a> for more info.</p>
</div>

## Avoid fancy character combinations in your links

Avoid for example in your link texts:

- ASCII art, example: \ō͡≡o˞̶
- Emoticons, example: <3
- Leetspeak, example: m8ts
- Excessive use of Emoji

ASCII art is invariably meaningless to screen reader users. Emoticons are occasionally interpretable, but are confusing and difficult to understand. “Leetspeak” is unpronounceable, and creates difficulties for comprehension. Emoji are independently accessible; they do have text alternatives. However, a large number of emoji can make the text effectively impossible to comprehend.

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> overload your link text with emoji.     
<a href="#self-1" id="self-1">I 👏 approve 👏 this 👏 message 👏 </a>.
</p>
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> keep your link text clean, to the point and simple.  
<a href="#self-2" id="self-2">I approve this message</a> 👏 .
</p>
</div>

## Avoid writing links in all caps

Sequences of all capital letters are harder to read for people with dyslexia, screen readers may interpret short capitalized words as abbreviations, and read the words out character by character. This is also true if text is capitalized using CSS.

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> use all caps as link text.      
<a href="#self-3" id="self-3">ACT NOW</a>.
</p>
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> use sentence case or title case as link text.    
<a href="#self-4" id="self-4">Act now</a> or <a href="#self-5" id="self-5">Act Now</a>.   
</p>
</div>

## Avoid using complete URLs as link text

Some URLs are highly readable, such as “wordpress.org”. Others are almost impossible to parse as language. In most cases, you should avoid using a URL as the visible link text. If you are explicitly referring to a web address, keep it short: [wordpress.org](https://www.wordpress.org) instead of [https://www.wordpress.org](https://www.wordpress.org).

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> use a url as link text:    
We keep track of all the issues in: <a href="https://github.com/wpaccessibility/wp-a11y-docs/issues/85">https://github.com/wpaccessibility/wp-a11y-docs/issues/85</a>.
</p>
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> write meaningful and readable link text:    
We keep track of all the issues in: <a href="https://github.com/wpaccessibility/wp-a11y-docs/issues/85">Content pages: create or review or rewrite</a>.
</p>
</div>

## Avoid the title attribute on links

You should not use the title attribute on links, because the title attribute is only available for sighted users on desktop using a mouse. Other users will miss that information. 

In addition, screen readers announce the title attribute inconsistently. You must be sure that all users get the information they need and the title attribute doesn’t provide that certainty.

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> use a title attribute on links.   
`<a href="some-url" title="download the PDF">manual</a>`    
<a href="#self-6" id="self-6" title="download the PDF">manual</a>
</p>
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> add all info in the link text, so everyone has the same information and it is always visible.  
`<a href="some-url">download the manual as PDF</a>`    
<a href="#self-7" id="self-7">download the manual as PDF</a>
</p>
</div>

## Resources

{: .resource-h3}
### WCAG Success Criteria for links

By giving a meaningful link text, you meet WCAG success criteria:
- [2.4.4 Link Purpose (In Context)](https://www.w3.org/WAI/WCAG22/quickref/#link-purpose-in-context) (level A).
- [2.4.9 Link Purpose (Link Only)](https://www.w3.org/WAI/WCAG22/quickref/#link-purpose-link-only) (level **AAA**).
- [2.5.3 Label in Name](https://www.w3.org/WAI/WCAG22/quickref/#label-in-name) (level A).

{: .resource-h3}
### Related pages in this documentation

[No ambiguous link text]({{site.baseurl}}/docs/accessibility-ready/theme-guidelines/no-ambiguous-link-text/) in the Theme guidelines for the WordPress accessibility-ready program.

{: .resource-h3}
### Other resources

- [Descriptive Link Text: The Art of Clear Digital Signposting](https://www.greadme.com/blog/accessibility/how-to-write-descriptive-link-text-complete-guide) by Saar Twito.
- [Designing Better Links UX](https://smart-interface-design-patterns.com/articles/links-ux/) on Smart Interface Design Patterns.
- [Writing for Web Accessibility ](https://www.w3.org/WAI/tips/writing/) by the W3C.
- [Links and Hypertext](https://webaim.org/techniques/hypertext/link_text) by WebAIM.
- [Creating the perfect link](https://www.a11y-collective.com/blog/the-perfect-link/) by The A11Y Collective.
