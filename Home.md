## HTML
HTML (HyperText Markup Language) is a language that uses certain signs (tags) to declare codes that must be interpreted by the browser so that the page can be displayed correctly.
With the help of tags, a web browser can distinguish between an HTML content and a simple content. HTML tags contain three main parts: opening tag, content and closing tag.
Some of HTML Tags
`</html>` — The root element
All web pages start with the html element. It’s also called the root element because it’s at the root of the tree of elements that make up a web page.
`</head>` — The document head
The head element contains information about the web page, as opposed to the web page content itself. There are many elements that you can put inside the head element
`</title>` — The page title
The title element contains the title of the page. The title is displayed in the browser’s title bar (the bar at the top of the browser window), as well as in bookmarks, search engine results, and many other places.
`</body>` — The page’s content
The body element appears after the head element in the page. It should contain all the content of your web page: text, images, and so on.\
`</h1> `— A section heading
HTML actually supports 6 heading elements: h1, h2, h3, h4, h5, and h6. h1 is for the most important headings, h2 is for less important subheadings, and so on. Typically you won’t need to use more than h1, h2 and h3, unless your page is very long and complex.
`</p>` — A paragraph
The p element lets you create paragraphs of text. Most browsers display paragraphs with a vertical gap between each paragraph, nicely breaking up the text.
`</a>` — A link
One of the most important elements in a web page, the a element lets you create links to other content. The content can be either on your own site or on another site.
To create a link, you wrap <a> and </a> tags around the content you want to use for the link, and supply the URL to link to in the <a> tag’s href attribute.
`<img>` — An image
The image element lets you insert images into your web pages. To insert an image, you first upload the image to your web server, then use an <img> tag to reference the uploaded image filename.
`</div>` — A block-level container for content
The div element is a generic container that you can use to add more structure to your page content. For example, you might group several paragraphs or headings that serve a similar purpose together inside a div element. Typically, div elements are used for things like:
Page headers and footers
Columns of content and sidebars
Highlighted boxes within the text flow
Areas of the page with a specific purpose, such as ad spots
Image galleries
`</span>` — An inline container for content
The span element is similar to div in that it’s used to add structure to your content. The difference is that div is a block-level element, while span is an inline element
Comments in HTML is a tag/element that is used to leave notes in our HTML documents. These notes can describe/purpose a section of HTML code, or can be used to provide recommendations, or even temporarily an HTML code for debugging purposes.
## CSS
CSS is a language you need to master in order to quickly create a good looking website. You just need to add the CSS code into the HTML file or create a CSS file to manage multiple pages at once.
CSS is one of the languages that you must know when learning to create a website. Without it, the appearance of the website will be less attractive, and it will take more effort to make changes to the display elements.
What is CSS Function?
In general, CSS serves to adjust the appearance of web pages based on HTML or other markup languages. But, there are still some other CSS functions, namely:
1. Speed up Web Page Loading
2. Easy Code Management
3. Offers More Display Variations
4. Make Websites Look Neat on All Screen Sizes
Tag Sizes
By default, a tag will inherit the size of its container.
The size classes (tiny, small, large, xlarge, xxlarge, xxxlarge, jumbo) can be used to modify the size of a tag:
Letter Tags
Containers Provides Equality
The container provides equality for all HTML container elements:
Common margins
Common paddings
Common alignments
Common fonts
Common colors
`<border>`Adds borders (top, right, bottom, left) to an element
Centering Elements
The center class is used to center-align elements
The padding-number classes add top and bottom padding to any HTML element:
`padding-16` Adds 16px top and bottom padding to an element
`padding-24` Adds 24px top and bottom padding to an element
`padding-32` Adds 32px top and bottom padding to an element
CSS Margin
margin Adds a 16px margin to all sides of an element
`margin-top`, `margin-right`, `margin-bottom`, `margin-left`
section class can be used to separate elements. It adds 16px top and bottom margin to any HTML element
CSS Display
The display classes allow you to display HTML elements in specific positions inside other HTML elements
`display-container` Container for w3-display-classes
`show` Shows an element (display: block)
`hide`Hides an element (display: none)
`mobile` Adds mobile-first responsiveness to any element.
Displays elements as block elements on mobile devices
`btn` A rectangular button with a shadow hover effect.
Default color is black.
`Prerequisites:` Basic computer literacy, a basic understanding of HTML and CSS.
`Objective:`To gain familiarity with what JavaScript is, what it can do, and how it fits into a website.

JavaScript is a scripting language, which is a language that does not require a compiler to run it but only with an interpreter. There is no need for a compilation process in order for the program to run. The Netscape Navigator and Internet Explorer web browsers are examples of one of the many interpreters because both browsers are equipped with a JavaScript Interpreter. But not all web browsers can be a javascript interpreter because not necessarily all browser is equipped with a JavaScript interpreter.
JavaScript is a text-based programming language used both on the client-side and server-side that allows you to make web pages interactive. 
## How Javascript Works
How Javascript Works on Your Website The Javascript programming language is usually embedded into web pages directly or is routed with a separate Javascript file. The Javascript programming language is a client-side language which means that the script is downloaded on the device owned by your website visitor which will then be processed there.
All processes performed by Javascript are executed by web visitors (clients). Web visitors send requests (requests) which will then be processed on the server. By going through a web browser, the results will be sent to web visitors.
The <script> Tag
In HTML, JavaScript code is inserted between <script> and </script> tags.
JavaScript Output
JavaScript can "display" data in different ways:
Writing into an HTML element, using innerHTML.
Writing into the HTML output using document.write().
Writing into an alert box, using window.alert().
Writing into the browser console, using console.log().
What are the capabilities of JavaScript?
Simple structure. 
Faster execution. 
Versatile function. 
Quite popular and widely used. 
Reduce server load. 
Always updated and developed.
The syntax of JavaScript is the set of rules that define a correctly structured JavaScript program. The examples below make use of the log function of the console object present in most browsers for standard text output.







