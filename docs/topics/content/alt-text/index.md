---
title: Alt text for images
layout: default
parent: Content and images
description: The alt attribute (alt text) is used to provide an alternative to the image for users who can’t see it.
nav_order: 2
contributors:
  - Rian Rietveld
  - Joe Dolson
  - Gary Jones
---

# Alternative text for images in the content

The alternative text or “alt text” is used to provide an alternative to an image for users who can’t see it. Screen readers will announce that alternative text, so visitors that can not see the image will also know what it shows and won’t miss information. How do you add good alt text in your WordPress content?

<div class="callout callout-info">
<p>
How to implement and name images in development is addressed in the "Frontend code" section <a href="{{site.baseurl}}/docs/topics/code/images/">Images</a> of this documentation.
</p>
</div>

## The alternative text describes the purpose of an image

Describe (for non-visual readers) the contents and purpose of the image in your alternate text. That purpose may depend on the context in which an image is used. 

Add alt text for images that contain text that is not contained in nearby text content.

Images with complex information, like infographics, should be described briefly in the alt text, and the information should be provided elsewhere on the page. 

If an image is used as a link, use the link target as alt text. More about linking images in [Images as links]({{site.baseurl}}/docs/topics/content/links/link-image/).

You can leave the alt text empty for images that are decorative and add no information to the content. Then a screen reader will skip that image and not announce it. 

In the _Web Accessibility Tutorials_ documentation of the W3C, the [alt text Decision Tree tool](https://www.w3.org/WAI/tutorials/images/decision-tree/) is an almost comprehensive guide that describes how to provide alternative text in various situations.

## Alt text in WordPress

In WordPress, you can add the alt text for an image in the Media Library, in the Attachment Details panel for an image. This alt text will be used by default when embedding this image in content.

![Screenshot of the attachment details of the WP A11y wapuu]({{site.baseurl}}/assets/images/attachment-details-wp-7-1.png)

When you add an image in the content using the Image Block, make sure the alt text still matches the purpose of the image as you are using it. The alt text for the image can be altered in the Block Settings and will only be used for this block.

![Screenshot of the Image block settings for alt text]({{site.baseurl}}/assets/images/img-block-alt-text-wp-7-1.png)

New in WordPress 7.1: When an image is purely decorative and adds no information to the content, you can label the image as decorative. This will prevent the image from being announced by a screen reader.

![Screenshot of the Image block settings for alt text, with the setting checked]({{site.baseurl}}/assets/images/img-block-alt-text-decorative-wp-7-1.png)

To pass WCAG, it's allowed to label an image as decorative if it adds no information to the content.
The reason to do so is that a decorative image doesn't need to add to the overload of information for screen reader users. 

However, some screen reader users also like to know what's on a decorative image if it adds to the mood of a page. Leonie Watson, a blind accessibility expert, wrote in [Text descriptions and emotion rich images](https://tink.uk/text-descriptions-and-emotion-rich-images/) "emotion rich images are important to blind people, particularly those who once had sight (and that's most of us)".

## Overall benefits of using a proper alt text

People who can't see your image can get equivalent information about it using their assistive technology, such as a screen reader or a Braille display.

The alt text also shows when the images are still loading, in the case of a slow internet connection.

The `alt` attribute helps with Search Engine Optimization. Google uses alt text along with computer vision algorithms and the contents of the page to understand the [subject of the image](https://support.google.com/webmasters/answer/114016).

Alt text also is useful for [Answer Engine Optimisation](https://dubbot.com/dubblog/2025/alt-text-and-answer-engine-optimization.html) (AEO), it provides essential information about the content in an image.

## Examples

### Don't add "Image of"

When announcing an image, the screen reader announces the alt text and the fact that it is an image. 

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> add the words "Image of", <code>Image of a nest of kittens.</code>.   
Screen readers already add the information that it's an image.
</p>
</div>

<div class="callout callout-tip">
<p>
<strong>Do:</strong> be brief and to the point.  
Add the alt text <code>A nest of kittens.</code>.
</p>
</div>

### Explain the essence of an image

Think about what you want to tell with an image and capture that in the alt text.

<div class="callout callout-warning">
<p>
<strong>Don't:</strong> describe everything that's on the image, like the alt text:  
"A photo of Jane, she is wearing her vintage dress by Dior, in her garden in full bloom, the sun is shining, she is smiling into the camera while holding a cup of coffee.".
</p>
</div>

In a fashion blog, the relevant information might be "wearing a vintage dress by Dior", on a gardening page the background garden might be most important, describe what's important in the image.

<div class="callout callout-info">
<p>
Be to the point, like the alt text for a portrait:  
"Jane, smiling into the camera.". 
</p>
<p>
The alt text for a photo of Jane, showing off her dress:   
"Jane, in vintage Dior.".    
</p>
<p>
The alt text for a photo of Jane in her garden:    
"Jane, in her garden in full bloom.".
</p>
</div>

## Resources

{: .resource-h3}
### WCAG Success Criterion for alternative text for images

By giving a meaningful image the proper alternative text, you meet WCAG success criterion [1.1.1 Non-text Content](https://www.w3.org/WAI/WCAG22/quickref/#non-text-content) (level A).

{: .resource-h3}
### Related pages in this documentation

- [Alternative text on images and graphics]({{site.baseurl}}/docs/accessibility-ready/theme-guidelines/alternative-text/) in the Theme guidelines for the WordPress accessibility-ready program.
- [7 Quick wins]({{site.baseurl}}/docs/start/quick-wins/) in Start with accessibility.
- [Images as links]({{site.baseurl}}/docs/topics/content/links/link-image/) in Standards and best practice, Content and images.
- [Alternative text for images, SVGs and icons in development]({{site.baseurl}}/docs/topics/code/images/alt-text/) in Standards and best practice, Frontend code.

{: .resource-h3}
### Other resources

- [An alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/), by the W3C.
- [Write helpful alt text](https://developers.google.com/tech-writing/accessibility/self-study/write-alt-text), by Google.
- [Are alt attributes required? Always?](https://www.joedolson.com/2015/03/are-alt-attributes-required-always/), by Joe Dolson.
- [Image SEO: alt tag and title tag optimization](https://yoast.com/image-seo-alt-tag-and-title-tag-optimization/), by Yoast.
- [The Rules of ALT](https://html.com/images/rules-of-alt/), by Jon Penland.
- [Text descriptions and emotion rich images](https://tink.uk/text-descriptions-and-emotion-rich-images/), by Léonie Watson.
