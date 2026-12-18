# HTML Basics --- Quick Reference

A beginner-friendly guide to the HTML elements and concepts used most
often.

## 1. Basic HTML Page Structure

``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Page</title>
</head>
<body>
  <h1>Hello, World!</h1>
  <p>This is my first HTML page.</p>
</body>
</html>
```

-   `<!DOCTYPE html>` --- tells the browser to use modern HTML.
-   `<html>` --- root element of the page.
-   `<head>` --- page information and metadata.
-   `<title>` --- text shown in the browser tab.
-   `<body>` --- visible page content.

## 2. Headings and Paragraphs

``` html
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Smaller Heading</h3>
<p>This is a paragraph.</p>
<br>
<hr>
```

-   Headings range from `<h1>` (largest/most important) to `<h6>`
    (smallest).
-   `<br>` adds a line break.
-   `<hr>` creates a thematic horizontal line.

## 3. Text Formatting

``` html
<strong>Important text</strong>
<b>Bold text</b>
<em>Emphasized text</em>
<i>Italic text</i>
<u>Underlined text</u>
<mark>Highlighted text</mark>
<small>Small text</small>
<del>Deleted text</del>
<ins>Inserted text</ins>
<sub>Subscript</sub>
<sup>Superscript</sup>
```

Prefer `<strong>` and `<em>` when the meaning matters, not just the
appearance.

## 4. Links

``` html
<a href="https://example.com">Visit Example</a>
<a href="about.html">About page</a>
<a href="#contact">Go to Contact section</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  Open in new tab
</a>
```

-   `href` --- destination of the link.
-   `target="_blank"` --- opens the link in a new tab.

## 5. Images

``` html
<img src="images/photo.jpg" alt="A description of the photo" width="300">
```

-   `src` --- image path or URL.
-   `alt` --- text description for accessibility and when the image
    cannot load.
-   `<img>` is a void element; it does not need a closing tag.

## 6. Lists

### Unordered list

``` html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

### Ordered list

``` html
<ol>
  <li>Learn HTML</li>
  <li>Learn CSS</li>
  <li>Learn JavaScript</li>
</ol>
```

## 7. Tables

``` html
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Yogesh</td>
      <td>23</td>
    </tr>
  </tbody>
</table>
```

-   `<table>` --- table container.
-   `<tr>` --- table row.
-   `<th>` --- header cell.
-   `<td>` --- data cell.
-   `<thead>` and `<tbody>` --- group table header and body rows.

## 8. Forms and Inputs

``` html
<form action="/submit" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" placeholder="Enter your name" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password:</label>
  <input type="password" id="password" name="password">

  <label for="message">Message:</label>
  <textarea id="message" name="message" rows="4"></textarea>

  <button type="submit">Submit</button>
</form>
```

### Common input types

``` html
<input type="text">
<input type="email">
<input type="password">
<input type="number">
<input type="tel">
<input type="date">
<input type="time">
<input type="file">
<input type="checkbox">
<input type="radio">
<input type="color">
<input type="range">
<input type="submit">
```

### Select dropdown

``` html
<label for="city">Choose a city:</label>
<select id="city" name="city">
  <option value="">Select one</option>
  <option value="delhi">Delhi</option>
  <option value="dehradun">Dehradun</option>
</select>
```

## 9. Semantic HTML Elements

Use elements that describe the purpose of their content.

``` html
<header>Page header</header>
<nav>Navigation links</nav>
<main>
  <section>
    <h2>About</h2>
    <p>Section content.</p>
  </section>
  <article>Independent article content</article>
  <aside>Related content</aside>
</main>
<footer>Page footer</footer>
```

Other useful elements:

``` html
<div>A generic block container</div>
<span>A generic inline container</span>
```

-   Use `<div>` when no more meaningful semantic element fits.
-   Use `<span>` for a small inline group of text or content.

## 10. Audio and Video

``` html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>

<video controls width="400">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

## 11. Useful Attributes

``` html
<p id="intro" class="text" title="Extra information">Hello</p>
<input type="text" placeholder="Type here" required>
<button disabled>Unavailable</button>
```

-   `id` --- unique identifier for an element.
-   `class` --- reusable name for styling or JavaScript.
-   `style` --- inline CSS.
-   `title` --- additional advisory information.
-   `hidden` --- hides an element.
-   `disabled` --- disables a form control.
-   `required` --- makes a form field required.
-   `placeholder` --- hint shown inside an input.

## 12. Adding CSS and JavaScript

``` html
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1 id="heading">Hello</h1>

  <script src="script.js" defer></script>
</body>
```

-   `<link>` connects an external CSS file.
-   `<script>` connects JavaScript.
-   `defer` runs the external script after HTML parsing is complete.

## 13. HTML Comments

``` html
<!-- This is an HTML comment. It is not displayed on the page. -->
```

## 14. HTML Entities

Use entities to display reserved characters.

``` html
&lt;    <!-- < -->
&gt;    <!-- > -->
&amp;   <!-- & -->
&quot;  <!-- " -->
&nbsp;  <!-- non-breaking space -->
```

## 15. Good Practices

1.  Use lowercase element and attribute names.
2.  Close non-void elements properly.
3.  Nest elements in the correct order.
4.  Add meaningful `alt` text to informative images.
5.  Connect every form `<label>` to its input using `for` and `id`.
6.  Use semantic elements such as `<header>`, `<main>`, and `<footer>`.
7.  Keep CSS and JavaScript in separate files for larger projects.
8.  Use only one main `<h1>` for the page's primary heading.
9.  Validate your HTML and test it in a browser.

## 16. Mini Practice Task

Create an `index.html` file containing:

-   A page title: `My Profile`
-   One `<h1>` with your name
-   A paragraph about yourself
-   Your photo with an `alt` attribute
-   A list of your skills
-   A link to a website
-   A contact form with name and email fields

## Helpful Learning Resources

-   [MDN HTML
    Guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
-   [MDN HTML Elements
    Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
-   [W3C HTML Validator](https://validator.w3.org/)

------------------------------------------------------------------------

**Remember:** HTML creates the structure of a webpage. CSS controls its
appearance, and JavaScript adds behavior.
