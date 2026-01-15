# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
one is a head and the other is a body.
The <head> section contains information about the webpage that is not shown directly on the page, such as the title, meta data, links to CSS files, and scripts. The <body> section contains all the visible content of the webpage, like text, images, buttons, and links. Anything the user sees or interacts with goes inside the <body>.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
Semantic elements describe the meaning and purpose of the content inside them, which makes the HTML easier to read and understand. They also improve accessibility for screen readers and help search engines better understand the structure of the page. Using semantic elements is better than using <div> tags for everything because it gives more meaning to the layout.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:

1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**
li {
background-color: yellow;
}

.vegetable {
color: green;
}

#favorite {
font-weight: bold;
}

```css

```

## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
The content is the actual text or image inside an element. Padding is the space between the content and the border, making the content easier to read. The border surrounds the padding and content, while the margin creates space outside the element, separating it from other elements.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
The problem box-sizing: border-box solves is that padding and borders no longer add extra width or height to an element. This makes sizing elements more predictable and easier to manage. We include it in a CSS reset so layouts behave consistently across the entire website.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
display: block makes an element take up the full width and start on a new line, while display: inline keeps elements on the same line but does not allow width or height to be set. display: inline-block stays on the same line but allows width and height styling. You might use inline-block for buttons in a navigation bar.
