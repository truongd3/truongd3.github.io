---
layout: page
title: LeetCode Note Taker Chrome Extension
description: A Chrome Extension to take note from GitHub lessons using Gemini Nano APIs
img: assets/img/projects/leetcode.png
redirect: https://www.youtube.com/watch?v=ksHkq5-BCIY
importance: 1
category: work
---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/1.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/3.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/5.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/leetcode.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

You can also put regular text between your rows of images.
Say you wanted to write a little bit about your project before you posted the rest of the images.
You describe how you toiled, sweated, _bled_ for your project, and then... you reveal its glory in the next row of images.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    You can also have artistically styled 2/3 + 1/3 images, like these.
</div>

The code is simple.
Just wrap your images with `<div class="col-sm">` and place them inside `<div class="row">` (read more about the <a href="https://getbootstrap.com/docs/4.4/layout/grid/">Bootstrap Grid</a> system).
To make images responsive, add `img-fluid` class to each; for rounded corners and shadows use `rounded` and `z-depth-1` classes.
Here's the code for the last row of images above:

{% raw %}

```javascript
async function analyzeAndSummarizeChunk(chunk) {
    const prompt = `
    Generate lecture notes from the following content in a structured HTML format. 
    Use proper semantic HTML tags, including headings, paragraphs, and code blocks where pseudocode exists.
    Don't include any !DOCTYPE tag, html tags, CSS syntax, styling formats, HTML comments, class, or id.
    Generate note that is as neat as possible.
    Follow strictly this structure:
    <div>
        <section>
            <h2>Section Name 1</h2>
            <p>Brief summary of the section.</p>
            <pre><code>Include any pseudocode exactly as it appears, if present. Leave empty if no pseudocode exists.</code></pre>
        </section>
        <section>
            <h2>Section Name 2</h2>
            <p>Brief summary of the section.</p>
            <pre><code>Include any pseudocode exactly as it appears, if present. Leave empty if no pseudocode exists.</code></pre>
        </section>
        ...
    </div>

    Content retrieved from webpage:
    ${chunk}
    `;

    const session = await ai.languageModel.create({
        systemPrompt: "You are an assistant specialized in generating LeetCode lecture notes.",
    });

    try {
        const result = await session.prompt(prompt);
        return result.replace(/^```html\s*/i, '').replace(/```$/i, '').trim();
    } catch (error) {
        console.error("Error in analyzeChunkWithPromptAPI:", error);
        return [];
    } finally {
        session.destroy();
    }
}
```

{% endraw %}
