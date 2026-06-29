Q1: What is CSS and how do you add it to an HTML page?

Answer:

CSS (Cascading Style Sheets) is a stylesheet language used to style and design HTML webpages. It controls colors, fonts, spacing, layouts, borders, backgrounds, and animations. CSS separates the design from the content, making websites easier to maintain, attractive, and responsive.

Three Ways to Add CSS

1. Inline CSS

<h1 style="color: blue;">Hello World</h1>

2. Internal CSS

<head>
<style>
h1{
color:green;
}
</style>
</head>

3. External CSS (Recommended)

index.html

<link rel="stylesheet" href="style.css">

style.css

h1{
color:red;
}

Why is External CSS Preferred?

Reusable on multiple pages.
Easy to maintain.
Keeps HTML clean.
Improves website performance through browser caching.

------------------------------------------------------------------------------------------

Q2: Explain CSS Selectors with Examples.

Answer:

CSS selectors are used to select HTML elements and apply styles to them.

1. Element Selector

p{
color:red;
}

2. Class Selector

.text{
color:blue;
}
<p class="text">Hello</p>

3. ID Selector

#header{
background:black;
color:white;
}
<div id="header">Header</div>

4. Group Selector

h1,p{
font-family:Arial;
}

5. Descendant Selector

div p{
color:green;
}

6. Child Selector

div > p{
color:orange;
}

7. Universal Selector

*{
margin:0;
padding:0;
box-sizing:border-box;
}

Class vs ID

ID has higher specificity than a class.
A class can be used on multiple elements.
An ID should be unique and used only once.
div > p selects only direct children.
div p selects all descendant paragraphs.

------------------------------------------------------------------------------------------


Q3: What is the CSS Box Model? Explain each layer.

Answer:

The CSS Box Model describes how every HTML element is displayed as a rectangular box. It has four layers:

Content: The actual text or image inside the element.
Padding: Space between the content and the border.
Border: The outline around the content and padding.
Margin: Space outside the border that separates elements.
Box Sizing

content-box (Default)
box-sizing:content-box;
Width does not include padding and border.

border-box (Recommended)
box-sizing:border-box;
Width includes content, padding, and border.

Code Example

.box{
width:300px;
padding:20px;
border:2px solid black;
margin:16px;
box-sizing:border-box;
}
------------------------------------------------------------------------------------------

Q4: Explain CSS Colors. What are the different ways to define a color?

Answer:

CSS colors are used to change the appearance of text, backgrounds, borders, and other HTML elements. CSS provides five common ways to define colors.

1. Named Colors

Uses predefined color names.

color: orange;

2. HEX Colors

Uses hexadecimal values.

color: #F97316;

3. RGB Colors

Defines colors using Red, Green, and Blue values.

color: rgb(249, 115, 22);

4. RGBA Colors

RGBA is the same as RGB but includes an Alpha (transparency) value.

color: rgba(249, 115, 22, 1);

5. HSL Colors

Defines colors using Hue, Saturation, and Lightness.

color: hsl(25, 95%, 53%);

Difference Between opacity and rgba()

opacity: 0.5; makes the entire element and its child elements transparent.
rgba() only makes the selected color transparent and does not affect child elements.


Code Task (Same Orange Color in All Formats)

.named{
color:orange;
}

.hex{
color:#F97316;
}

.rgb{
color:rgb(249,115,22);
}

.rgba{
color:rgba(249,115,22,1);
}

.hsl{
color:hsl(25,95%,53%);
}

------------------------------------------------------------------------------------------

Q5: What are CSS Units? Explain px, %, rem, em, vh, and vw.

Answer:

CSS units are used to define the size of elements, text, spacing, and layouts.

px (Pixels)

A fixed unit used for borders, icons, and small elements.

width:300px;

% (Percentage)

Relative to the parent element.

width:50%;

rem (Root EM)

Relative to the root (html) font size. By default, 1rem = 16px.

font-size:1.5rem;

em

Relative to the font size of the parent element.

padding:2em;

vh (Viewport Height)

1vh equals 1% of the browser window height.

height:100vh;

vw (Viewport Width)

1vw equals 1% of the browser window width.

width:100vw;

Important Points

1rem = 16px by default.
% is relative to the parent element.
vh stands for Viewport Height.
rem is better than px for font sizes because it improves accessibility and user scaling.

Code Task

.hero{
height:100vh;
font-size:clamp(2rem,5vw,4rem);
max-width:60rem;
margin:auto;
}

------------------------------------------------------------------------------------------


Q6: What is CSS Specificity and how does the Cascade work?

Answer:

CSS Specificity is the rule the browser uses to decide which CSS style should be applied when multiple rules target the same element.

Specificity Order

Inline Style = 1000
ID Selector = 100
Class, Attribute, Pseudo-class = 10
Element Selector = 1
Universal Selector = 0

Cascade

The cascade decides the final style based on:

Importance (!important)
Specificity
Source order (last rule wins if specificity is equal)
Inheritance

What does !important do?

It overrides normal CSS rules, but it should be avoided because it makes CSS difficult to maintain.


Code Task

HTML

<p id="intro" class="text">Hello</p>

CSS

p{
color:blue;
}

.text{
color:green;
}

#intro{
color:red;
}

Which color wins?

The text will be red because the ID selector has the highest specificity.

------------------------------------------------------------------------------------------


Q7: Explain CSS Flexbox. How does it differ from block layout?

Answer:

CSS Flexbox (Flexible Box Layout) is a one-dimensional layout system used to arrange elements in a row or column. When display: flex; is applied to a container, all its direct child elements become flex items. Flexbox makes it easy to align, distribute, and resize items without using floats or complex positioning.

Important Flexbox Properties

1. display: flex;
Turns a normal container into a flex container.

.container{
    display: flex;
}

2. flex-direction
Sets the direction of flex items.

.container{
    flex-direction: row;
    /* column, row-reverse, column-reverse */
}

3. justify-content
Aligns items along the main axis (horizontal by default).

.container{
    justify-content: space-between;
}

4. align-items
Aligns items along the cross axis (vertical by default).

.container{
    align-items: center;
}

5. flex-wrap
Allows items to move to the next line if there is not enough space.

.container{
    flex-wrap: wrap;
}

6. gap
Adds spacing between flex items.

.container{
    gap: 20px;
}

7. flex: 1
Allows an item to grow and take equal available space.

.item{
    flex: 1;
}

Difference Between Flexbox and Block Layout

Flexbox	Block Layout
Arranges items in rows or columns	Places elements one below another
Easy alignment and spacing	Limited alignment options
Best for navigation bars, cards, and layouts	Best for normal page content

Real-world Uses

Navigation bars
Card layouts
Image galleries
Pricing sections


Code Task (Flexbox Navbar)

.navbar{
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 30px;
}

.nav-links{
    display: flex;
    gap: 20px;
    list-style: none;
}

.nav-links a{
    text-decoration: none;
    color: black;
}

------------------------------------------------------------------------------------------


Q8: What are CSS Pseudo-classes and Pseudo-elements?

Answer:

Pseudo-classes and pseudo-elements allow developers to style elements without adding extra HTML.

Pseudo-class (:) styles an element based on its state.
Pseudo-element (::) styles a specific part of an element or creates virtual content.
Pseudo-classes

:hover

button:hover{
    background: orange;
    color: white;
}

:focus

input:focus{
    border:2px solid blue;
}

:nth-child()

li:nth-child(2n){
    background:#eee;
}

:not()

p:not(.active){
    color:gray;
}
Pseudo-elements

::before

.featured::before{
    content:"★ ";
    color:orange;
}

::after

h1::after{
    content:"!";
}

::placeholder

input::placeholder{
    color:gray;
}

Content Property

The content property is required for ::before and ::after to display generated content.

Code Task

button:hover{
    background: orange;
    color: white;
}

.featured::before{
    content:"★ ";
    color:orange;
}

input::placeholder{
    color:gray;
}

------------------------------------------------------------------------------------------


Q9: Explain CSS Transitions and Animations.

Answer:

CSS Transitions and Animations add motion to web pages without JavaScript.

A Transition smoothly changes a property from one value to another when an event occurs, such as hovering over an element.

An Animation can run automatically using @keyframes without requiring a user action.

Transition Shorthand
transition: transform 0.3s ease 0s;
Property → transform
Duration → 0.3s
Timing Function → ease
Delay → 0s
Timing Functions
ease – Slow start and slow end.
ease-in – Slow start.
ease-out – Slow end.
linear – Constant speed.
Keyframes
@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}
Animation Shorthand
.card{
    animation: fadeIn 1s ease forwards;
}
animation-fill-mode: forwards

Keeps the element in its final state after the animation ends.

Why use transform and opacity?

They are faster because the browser can animate them without recalculating the page layout, resulting in smoother performance.


Code Task

.card{
    padding:20px;
    border-radius:10px;
    transition:transform .3s ease, box-shadow .3s ease;
    animation:fadeIn .8s ease forwards;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 10px 20px rgba(0,0,0,.2);
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

------------------------------------------------------------------------------------------


Q10: What is Responsive Web Design? Explain Media Queries, CSS Variables, and the Mobile-First Approach.

Answer:

Responsive Web Design (RWD) is a technique used to create websites that automatically adjust to different screen sizes such as mobile phones, tablets, laptops, and desktops. It improves readability, usability, and user experience on all devices.

Part A – Media Queries

Media Queries apply different CSS rules based on screen size or device features.

Syntax

@media (min-width:768px){
    body{
        font-size:18px;
    }
}

Common Breakpoints

Mobile: Up to 767px
Tablet: 768px – 1023px
Laptop: 1024px – 1439px
Desktop: 1440px and above
Part B – Mobile-First Approach

The Mobile-First approach means designing the website for small screens first and then adding styles for larger screens using min-width.

Benefits

Better performance on mobile devices.
Cleaner and more maintainable code.
Industry-standard approach.
Improves user experience.
Part C – CSS Variables

CSS Variables (Custom Properties) store reusable values that can be used throughout the stylesheet.

Define Variables

:root{
    --primary:#2563eb;
    --font-size:1rem;
    --spacing:16px;
}

Use Variables

button{
    background:var(--primary);
    font-size:var(--font-size);
    padding:var(--spacing);
}

Dark Mode

[data-theme="dark"]{
    --primary:#60a5fa;
    background:#121212;
    color:white;
}

Code Task
:root{
    --primary:#2563eb;
    --font-size:1rem;
    --spacing:16px;
}

body{
    font-size:var(--font-size);
    color:var(--primary);
    padding:var(--spacing);
}

[data-theme="dark"]{
    --primary:#60a5fa;
    background:#121212;
    color:#ffffff;
}

@media (min-width:768px){
    body{
        font-size:1.1rem;
    }
}

@media (min-width:1024px){
    body{
        font-size:1.2rem;
    }
}

