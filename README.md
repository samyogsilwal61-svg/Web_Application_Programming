# Samyog Portfolio

This is my WAP assignment. It is a simple portfolio page. In Assignment 1 I made it with only HTML and in Assignment 2 I styled it with CSS.

## About the project

I am a third-year computer engineering student. I made this page to learn the basics of HTML and CSS. It has been made for my assignment using Sir reference.

- Assignment 1: HTML page (structure and content)
- Assignment 2: Styling the profile page with an external stylesheet `style.css`

## What is in the page

- Header with my name and nav links
- About Me section with a photo and a link to MDN Web Docs
- Education section with a table with border 1
- Interests and Goals section with a list of hobbies and goals using ordered list and unordered list
- Contact Me form with name, email, phone with 10 numbers , gender with box and only checks one , program with dropdown , interests and message
- Footer with a back to top link and @ <- this

## HTML things I used

- Headings, paragraphs and links
- Image with alt text
- Table
- Unordered list and ordered list
- Form with input, radio, checkbox, select and textarea
- tags like header, nav, main, section and footer
- class attributes and div tags so CSS can pick the elements (Assignment 2)

## CSS things I used

- External stylesheet linked in the head with `<link rel="stylesheet" href="style.css">`
- No inline style and no style block. All styling is in `style.css`
- `box-sizing: border-box` on all elements using `*` selector
- Font family with fallback, line height, background colour, text colour and heading colour
- h1 is bigger than h2
- Element, class, group, descendant and pseudo-class selectors (`:hover` and `:focus`)
- Header as a coloured banner with centered text
- Nav links in a row using Flexbox with `justify-content`, `gap`, no underline, padding and hover colour
- Box model: every section is a card with background, border, rounded corners, padding and margin
- `max-width` and `margin: 0 auto` to keep the main area in the center
- Round profile photo using `border-radius: 50%`
- Hobbies and goals side by side using Flexbox and `flex-wrap`. They go to separate lines on a narrow window
- Table with `border-collapse`, padding in cells and coloured header row
- Form fields with padding, border, rounded corners and `:focus` style. A class `field` is used so radio buttons and checkboxes are not stretched
- Send button with style and hover effect

## Files

- `profile.html` is the main page
- `style.css` is the stylesheet (Assignment 2)
- `images/profile.jpg` is a dummy profile photo

## How to open

Keep `profile.html`, `style.css` and the `images` folder in the same place. Then open `profile.html` in any browser.

## Note

The Send button does not send the message anywhere. It only checks the form (required fields, email and 10 digit phone number). I will add JavaScript, when I learn it.

The Contact Me heading is h1 in the HTML, so I made it look like the other headings using `main h1` in the CSS.

## Made by

Samyog Silwal
