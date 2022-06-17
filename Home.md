## HTML
HTML (HyperText Markup Language) is a language that uses certain signs (tags) to declare codes that must be interpreted by the browser so that the page can be displayed correctly.
With the help of tags, a web browser can distinguish between an HTML content and a simple content. HTML tags contain three main parts: opening tag, content and closing tag.
Some of HTML Tags
<br>`</html>` — The root element
All web pages start with the html element. It’s also called the root element because it’s at the root of the tree of elements that make up a web page.
<br>`</head>` — The document head
The head element contains information about the web page, as opposed to the web page content itself. There are many elements that you can put inside the head element
<br>`</title>` — The page title
The title element contains the title of the page. The title is displayed in the browser’s title bar (the bar at the top of the browser window), as well as in bookmarks, search engine results, and many other places.
<br>`</body>` — The page’s content
The body element appears after the head element in the page. It should contain all the content of your web page: text, images, and so on.# 
<br>`</h1> `— A section heading HTML actually supports 6 heading elements: h1, h2, h3, h4, h5, and h6. h1 is for the most important headings, h2 is for less important subheadings, and so on. Typically you won’t need to use more than h1, h2 and h3, unless your page is very long and complex.
<br># `</p>` — A paragraph
The p element lets you create paragraphs of text. Most browsers display paragraphs with a vertical gap between each paragraph, nicely breaking up the text. <br>`</a>` — A link One of the most important elements in a web page, the a element lets you create links to other content. The content can be either on your own site or on another site.
To create a link, you wrap <a> and </a> tags around the content you want to use for the link, and supply the URL to link to in the <a> tag’s href attribute.
<br>`<img>` — An image
The image element lets you insert images into your web pages. To insert an image, you first upload the image to your web server, then use an <img> tag to reference the uploaded image filename.
<br>`</div>` — A block-level container for content
The div element is a generic container that you can use to add more structure to your page content. For example, you might group several paragraphs or headings that serve a similar purpose together inside a div element. Typically, div elements are used for things like:
Page headers and footers
Columns of content and sidebars
Highlighted boxes within the text flow
Areas of the page with a specific purpose, such as ad spots
Image galleries
<br>`</span>` — An inline container for content
The span element is similar to div in that it’s used to add structure to your content. The difference is that div is a block-level element, while span is an inline element
<br>Comments in HTML is a tag/element that is used to leave notes in our HTML documents. These notes can describe/purpose a section of HTML code, or can be used to provide recommendations, or even temporarily an HTML code for debugging purposes.
## CSS
<br>`Prerequisites:` Basic computer literacy, a basic understanding of HTML and CSS.
<br>`Objective:`To gain familiarity with what JavaScript is, what it can do, and how it fits into a website.
CSS is a language you need to master in order to quickly create a good looking website. You just need to add the CSS code into the HTML file or create a CSS file to manage multiple pages at once.
CSS is one of the languages that you must know when learning to create a website. Without it, the appearance of the website will be less attractive, and it will take more effort to make changes to the display elements.
What is CSS Function?
In general, CSS serves to adjust the appearance of web pages based on HTML or other markup languages. But, there are still some other CSS functions, namely:
* Speed up Web Page Loading
* Easy Code Management
* Offers More Display Variations
* Make Websites Look Neat on All Screen Sizes

Tag Sizes
<br>By default, a tag will inherit the size of its container.
The size classes (tiny, small, large, xlarge, xxlarge, xxxlarge, jumbo) can be used to modify the size of a tag:
Letter Tags
<br>Containers Provides Equality
<br>The container provides equality for all HTML container elements:
* Common margins
* Common paddings
* Common alignments
* Common fonts
* Common colors

`<border>`Adds borders (top, right, bottom, left) to an element
Centering Elements
The center class is used to center-align elements
<br>The padding-number classes add top and bottom padding to any HTML element:
<br>`padding-16` Adds 16px top and bottom padding to an element
<br>`padding-24` Adds 24px top and bottom padding to an element
<br>`padding-32` Adds 32px top and bottom padding to an element
<br>CSS Margin
<br>Margin Adds a 16px margin to all sides of an element
<br>`margin-top`, `margin-right`, `margin-bottom`, `margin-left`
<br>section class can be used to separate elements. It adds 16px top and bottom margin to any HTML element
<br>CSS Display
<br>The display classes allow you to display HTML elements in specific positions inside other HTML elements
<br>`display-container` Container for display-classes
<br>`show` Shows an element (display: block)
<br>`hide`Hides an element (display: none)
<br>`mobile` Adds mobile-first responsiveness to any element.
<br>Displays elements as block elements on mobile devices
<br>`btn` A rectangular button with a shadow hover effect.
<br>Default color is black.
<br>The CSS height and width properties are used to set the height and width of an element.
<br>Text Color
<br>The color property is used to set the color of the text. The color is specified by:
`a color name - like "red"`
`a HEX value - like "#ff0000"`
`an RGB value - like "rgb(255,0,0)"`

The font-family property should hold several font names as a "fallback" system, to ensure maximum compatibility between browsers/operating systems. Start with the font you want, and end with a generic family (to let the browser pick a similar font in the generic family, if no other fonts are available). The font names should be separated with comma. Read more about fallback fonts in the [next chapter]
<br>The font-style property is mostly used to specify italic text.
This property has three values:
<br>`normal` - The text is shown normally
<br>`italic` - The text is shown in italics
<br>`oblique` - The text is "leaning" (oblique is very similar to italic, but less supported)
<br>Font Size
<br>The font-size property sets the size of the text.
<br>Being able to manage the text size is important in web design. However, you should not use font size adjustments to make paragraphs look like headings, or headings look like paragraphs.
<br>Always use the proper HTML tags, like <h1> - <h6> for headings and <p> for paragraphs.
The font-size value can be an absolute, or relative size.

How To Add Icons
The simplest way to add an icon to your HTML page, is with an icon library, such as Font Awesome.
Add the name of the specified icon class to any inline HTML element (like <i> or <span>).
All the icons in the icon libraries below, are scalable vectors that can be customized with CSS (size, color, shadow, etc.)




## Javascript
JavaScript is a scripting language, which is a language that does not require a compiler to run it but only with an interpreter. There is no need for a compilation process in order for the program to run. The Netscape Navigator and Internet Explorer web browsers are examples of one of the many interpreters because both browsers are equipped with a JavaScript Interpreter. But not all web browsers can be a javascript interpreter because not necessarily all browser is equipped with a JavaScript interpreter.
JavaScript is a text-based programming language used both on the client-side and server-side that allows you to make web pages interactive. 
### How Javascript Works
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
* Simple structure. 
* Faster execution. 
* Versatile function. 
* Quite popular and widely used. 
* Reduce server load. 
* Always updated and developed.

The syntax of JavaScript is the set of rules that define a correctly structured JavaScript program. The examples below make use of the log function of the console object present in most browsers for standard text output.
<br>JavaScript can be implemented using JavaScript statements that are placed within the <script>... `</script>` HTML tags in a web page.
You can place the <script> tags, containing your JavaScript, anywhere within your web page, but it is normally recommended that you should keep it within the `<head>` tags.
<br>The `<script>` tag alerts the browser program to start interpreting all the text between these tags as a script. A simple syntax of your JavaScript will appear as follows.
The script tag takes two important attributes −

Language − This attribute specifies what scripting language you are using. Typically, its value will be javascript. Although recent versions of HTML (and XHTML, its successor) have phased out the use of this attribute.

Type − This attribute is what is now recommended to indicate the scripting language in use and its value should be set to "text/javascript".
Comments in JavaScript
JavaScript supports both C-style and C++-style comments
* Any text between a // and the end of a line is treated as a comment and is ignored by JavaScript.
* Any text between the characters /* and */ is treated as a comment. This may span multiple lines.
* JavaScript also recognizes the HTML comment opening sequence <!--. JavaScript treats this as a single-line comment, just as it does the // comment.
* The HTML comment closing sequence --> is not recognized by JavaScript so it should be written as 
There is a flexibility given to include JavaScript code anywhere in an HTML document. However the most preferred ways to include JavaScript in an HTML file are as follows −
Script in <head>...</head> section.
Script in <body>...</body> section.
Script in <body>...</body> and <head>...</head> sections.
Script in an external file and then include in <head>...</head> section.
JavaScript Datatypes
One of the most fundamental characteristics of a programming language is the set of data types it supports. These are the type of values that can be represented and manipulated in a programming language.

JavaScript allows you to work with three primitive data types −
Numbers, eg. 123, 120.50 etc.
<br>Strings of text e.g. "This text string" etc.
Boolean e.g. true or false.
JavaScript also defines two trivial data types, null and undefined, each of which defines only a single value. In addition to these primitive data types, JavaScript supports a composite data type known as object. We will cover objects in detail in a separate chapter.
JavaScript Variables
Like many other programming languages, JavaScript has variables. Variables can be thought of as named containers. You can place data into these containers and then refer to the data simply by naming the container.
Before you use a variable in a JavaScript program, you must declare it. Variables are declared with the var keyword as follows.

JavaScript Variable Scope
The scope of a variable is the region of your program in which it is defined. JavaScript variables have only two scopes.
<br>Global Variables − A global variable has global scope which means it can be defined anywhere in your JavaScript code.
<br>Local Variables − A local variable will be visible only within a function where it is defined. Function parameters are always local to that function.

JavaScript Variable Names
While naming your variables in JavaScript, keep the following rules in mind.
<br>You should not use any of the JavaScript reserved keywords as a variable name. These keywords are mentioned in the next section. For example, break or boolean variable names are not valid.
<br>JavaScript variable names should not start with a numeral (0-9). They must begin with a letter or an underscore character. For example, 123test is an invalid variable name but _123test is a valid one.
<br>JavaScript variable names are case-sensitive. For example, Name and name are two different variables.
JavaScript supports the following types of operators.

Arithmetic Operators
Comparison Operators
Logical (or Relational) Operators
Assignment Operators
Conditional (or ternary) Operators

Arithmetic Operators
<br>`+ Addition`
Adds two operands
<br>`- Subtraction`
Subtracts the second operand from the first
<br>`* Multiplication`
Multiply both operands
<br>`/ (Division)`
Divide the numerator by the denominator
<br>`% (Modulus)`
Outputs the remainder of an integer division
<br>`++ (Increment)`
Increases an integer value by one
<br>`-- (Decrement)`
Decreases an integer value by one

Comparison Operators
JavaScript supports the following comparison operators
= = (Equal)

Checks if the value of two operands are equal or not, if yes, then the condition becomes true.
<br>`!= (Not Equal)`
Checks if the value of two operands are equal or not, if the values are not equal, then the condition becomes true
<br>`> (Greater than)`
Checks if the value of the left operand is greater than the value of the right operand, if yes, then the condition becomes true.
<br>`< (Less than)`
Checks if the value of the left operand is less than the value of the right operand, if yes, then the condition becomes true.
<br>`>= (Greater than or Equal to)`
Checks if the value of the left operand is greater than or equal to the value of the right operand, if yes, then the condition becomes true.
<br>`<= (Less than or Equal to)`
Checks if the value of the left operand is less than or equal to the value of the right operand, if yes, then the condition becomes true.

Logical Operators
JavaScript supports the following logical operators
<br>`&& (Logical AND)`
If both the operands are non-zero, then the condition becomes true.
<br>`|| (Logical OR)`
If any of the two operands are non-zero, then the condition becomes true.
<br>`! (Logical NOT)`
Reverses the logical state of its operand. If a condition is true, then the Logical NOT operator will make it false

Bitwise Operators
JavaScript supports the following bitwise operators
<br>`& (Bitwise AND)`
It performs a Boolean AND operation on each bit of its integer arguments.
<br>`| (BitWise OR)`
It performs a Boolean OR operation on each bit of its integer arguments.
<br>`^ (Bitwise XOR)`
It performs a Boolean exclusive OR operation on each bit of its integer arguments. Exclusive OR means that either operand one is true or operand two is true, but not both.
<br>`~ (Bitwise Not)`
It is a unary operator and operates by reversing all the bits in the operand.
<br>`<< (Left Shift)`
It moves all the bits in its first operand to the left by the number of places specified in the second operand. New bits are filled with zeros. Shifting a value left by one position is equivalent to multiplying it by 2, shifting two positions is equivalent to multiplying by 4, and so on.
<br>`>> (Right Shift)`
Binary Right Shift Operator. The left operand’s value is moved right by the number of bits specified by the right operand.
<br>`>>> (Right shift with Zero)`
This operator is just like the >> operator, except that the bits shifted in on the left are always zero.

Assignment Operators
<br>`= (Simple Assignment )`
Assigns values from the right side operand to the left side operand
<br>`+= (Add and Assignment)`
It adds the right operand to the left operand and assigns the result to the left operand.
<br>`−= (Subtract and Assignment)`
It subtracts the right operand from the left operand and assigns the result to the left operand.
<br>`*= (Multiply and Assignment)`
It multiplies the right operand with the left operand and assigns the result to the left operand.
<br>`/= (Divide and Assignment)`
It divides the left operand with the right operand and assigns the result to the left operand.
<br>`%= (Modules and Assignment)`
It takes modulus using two operands and assigns the result to the left operand.

type of Operator
The type of operator is a unary operator that is placed before its single operand, which can be of any type. Its value is a string indicating the data type of the operand.
The type of operator evaluates to `"number"`, `"string"`, or `"boolean"` if its operand is a number, string, or boolean value and returns true or false based on the evaluation.

While writing a program, there may be a situation when you need to adopt one out of a given set of paths. In such cases, you need to use conditional statements that allow your program to make correct decisions and perform right actions.

JavaScript - if...else Statement
<br>JavaScript supports conditional statements which are used to perform different actions based on different conditions. Here we will explain the if..else statement.
<br>if statement
<br>The `if statement` is the fundamental control statement that allows JavaScript to make decisions and execute statements conditionally.
<br>The 'if...else' statement is the next form of control statement that allows JavaScript to execute statements in a more controlled way.
<br>The `if...else if...` statement is an advanced form of if…else that allows JavaScript to make a correct decision out of several conditions.

The objective of a switch statement is to give an expression to evaluate and several different statements to execute based on the value of the expression. The interpreter checks each case against the value of the expression until a match is found. If nothing matches, a default condition will be used.
<br>The break statements indicate the end of a particular case. If they were omitted, the interpreter would continue executing each statement in each of the following cases.
We will explain break statement in Loop Control chapter.

The 'for' loop is the most compact form of looping. It includes the following three important parts −
<br>The loop initialization where we initialize our counter to a starting value. The initialization statement is executed before the loop begins.
<br>The test statement which will test if a given condition is true or not. If the condition is true, then the code given inside the loop will be executed, otherwise the control will come out of the loop.
<br>The iteration statement where you can increase or decrease your counter.

The for...in loop is used to loop through an object's properties. As we have not discussed Objects yet, you may not feel comfortable with this loop. But once you understand how objects behave in JavaScript, you will find this loop very useful.
<br>JavaScript provides full control to handle loops and switch statements. There may be a situation when you need to come out of a loop without reaching its bottom. There may also be a situation when you want to skip a part of your code block and start the next iteration of the loop.
<br>To handle all such situations, JavaScript provides break and continue statements. These statements are used to immediately come out of any loop or to start the next iteration of any loop respectively.
<br>The break Statement
<br>The break statement, which was briefly introduced with the switch statement, is used to exit a loop early, breaking out of the enclosing curly braces.

A function is a group of reusable code which can be called anywhere in your program. This eliminates the need of writing the same code again and again. It helps programmers in writing modular codes. Functions allow a programmer to divide a big program into a number of small and manageable functions.
<br>Like any other advanced programming language, JavaScript also supports all the features necessary to write modular code using functions. You must have seen functions like alert() and write() in the earlier chapters. We were using these functions again and again, but they had been written in core JavaScript only once.
<br>JavaScript allows us to write our own functions as well. This section explains how to write your own functions in JavaScript.
<br>Function Definition
<br>Before we use a function, we need to define it. The most common way to define a function in JavaScript is by using the function keyword, followed by a unique function name, a list of parameters (that might be empty), and a statement block surrounded by curly braces.

JavaScript Events
<br>JavaScript's interaction with HTML is handled through events that occur when the user or the browser manipulates a page.
<br>`onclick Event Type`
<br>This is the most frequently used event type which occurs when a user clicks the left button of his mouse. You can put your validation, warning etc., against this event type.
<br>`onsubmit Event Type`
<br>onsubmit is an event that occurs when you try to submit a form. You can put your form validation against this event type.
<br>`onmouseover and onmouseout`
<br>These two event types will help you create nice effects with images or even with text as well. The onmouseover event triggers when you bring your mouse over any element and the onmouseout triggers when you move your mouse out from that element. Try the following example.

Java Cookies are a plain text data record of 5 variable-length fields −
<br>`Expires` − The date the cookie will expire. If this is blank, the cookie will expire when the visitor quits the browser.
<br>`Domain` − The domain name of your site.
<br>`Path` − The path to the directory or web page that set the cookie. This may be blank if you want to retrieve the cookie from any directory or page.
<br>`Secure` − If this field contains the word "secure", then the cookie may only be retrieved with a secure server. If this field is blank, no such restriction exists.
<br>`Name=Value` − Cookies are set and retrieved in the form of key-value pairs

<br>JavaScript is an Object Oriented Programming (OOP) language. A programming language can be called object-oriented if it provides four basic capabilities to developers −
`Encapsulation` − the capability to store related information, whether data or methods, together in an object.
`Aggregation` − the capability to store one object inside another object.
`Inheritance` − the capability of a class to rely upon another class (or number of classes) for some of its properties and methods.
`Polymorphism` − the capability to write one function or method that works in a variety of different ways.

Java Number
<br>The Number object represents numerical date, either integers or floating-point numbers. In general, you do not need to worry about Number objects because the browser automatically converts number literals to instances of the number class.
<br>The Boolean object represents two values, either "true" or "false". If value parameter is omitted or is 0, -0, null, false, NaN, undefined, or the empty string (""), the object has an initial value of false.
<br>The String object lets you work with a series of characters; it wraps Javascript's string primitive data type with a number of helper methods.1

The Array object lets you store multiple values in a single variable. It stores a fixed-size sequential collection of elements of the same type. An array is used to store a collection of data, but it is often more useful to think of an array as a collection of variables of the same type.

The Date object is a datatype built into the JavaScript language. Date objects are created with the new Date( ) as shown below.
<br>Once a Date object is created, a number of methods allow you to operate on it. Most methods simply allow you to get and set the year, month, day, hour, minute, second, and millisecond fields of the object, using either local time or UTC (universal, or GMT) time.

The math object provides you properties and methods for mathematical constants and functions. Unlike other global objects, Math is not a constructor. All the properties and methods of Math are static and can be called by using Math as an object without creating it.

A regular expression is an object that describes a pattern of characters.
The JavaScript RegExp class represents regular expressions, and both String and RegExp define methods that use regular expressions to perform powerful pattern-matching and search-and-replace functions on text.
`pattern` − A string that specifies the pattern of the regular expression or another regular expression.
`attributes` − An optional string containing any of the "g", "i", and "m" attributes that specify global, case-insensitive, and multi-line matches, respectively.

The way a document content is accessed and modified is called the Document Object Model, or DOM. The Objects are organized in a hierarchy. This hierarchical structure applies to the organization of objects in a Web document.
<br>`Window object` − Top of the hierarchy. It is the outmost element of the object hierarchy.
<br>`Document object` − Each HTML document that gets loaded into a window becomes a document object. The document contains the contents of the page.
<br>`Form object `− Everything enclosed in the `form` tags sets the form object.
<br>`Form control elements` − The form object contains all the elements defined for that object such as text fields, buttons, radio buttons, and checkboxes.




