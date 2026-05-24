STARLIGHT KITCHEN - RESTAURANT MENU PROJECT
===========================================

OVERVIEW
--------
This project is a single-page fictional restaurant website built for the
Codédex "Restaurant Menu" exercise. It includes one HTML page, a CSS
stylesheet (Codédex starter template), and this documentation file.

FILES
-----
1. restaurant_menu.html - Main page structure and content
2. styles.css           - Visual styling from the Codédex CSS template
3. README.txt           - This file (project documentation)

HOW IT WAS MADE
---------------
- Started with <!DOCTYPE html> and a complete semantic HTML5 document.
- Linked styles.css in the <head> for layout and typography.
- Used a fictional restaurant name: "Starlight Kitchen".
- Placed all visible content inside a .container div to match the CSS layout.
- Used external Unsplash image URLs for the header and menu item photos
  (requires an internet connection when viewing in a browser).

HTML ELEMENTS USED
------------------

Document & head:
  <!DOCTYPE html>, <html>, <head>, <meta charset>, <meta viewport>,
  <title>, <link>

Body structure:
  <body>, <div class="container">

Header (<header>):
  <img id="header-img">     - Restaurant hero image (required id)
  <h1>                      - Restaurant name
  <p class="about">         - Short intro (styled by .about in CSS)
  <nav class="links">       - In-page navigation
  <h2> + <a href="#menu">   - Nav link to menu section
  <h2> + <a href="#order-form"> - Nav link to order form section

Main (<main>):
  Section 1 - id="menu":
    <section>, <h2>Menu</h2>
    Three <article> elements, each containing:
      <img>                 - Menu item photo
      <h3>                  - Item name
      <p> with <em>         - Description + italicized price

  Section 2 - id="order-form":
    <section>, <h2>Place Your Order</h2>
    <form action="#" method="post">
      <fieldset> + <legend> - Grouped form controls

      Number inputs (min="0"):
        - pizza-qty  (Cosmic Margherita Pizza)
        - pasta-qty  (Nebula Pasta Primavera)
        - burger-qty (Meteor Burger)
        Each paired with a <label for="...">

      Checkbox inputs (sides / add-ons):
        - side-fries, side-salad, side-bread
        Each inside a <label> wrapping the input

      Radio inputs (drink size):
        - drink-small, drink-medium, drink-large
        Same name="drink_size" so only one can be selected

      Textarea inputs:
        - burger-requests (special requests for Meteor Burger)
        - order-notes (general order notes)

      Submit:
        <input type="submit" value="Go To Checkout">

Footer (<footer>):
  <p>Made with love by Mannan</p>
  (Replace "Mannan" with your Codédex username if different.)

ACCESSIBILITY NOTES
-------------------
- All form controls have associated <label> elements (required).
- Images include alt text describing the content.
- Navigation uses aria-label on <nav>.
- Fieldsets group related inputs for clearer structure.

CSS CLASSES (from Codédex template)
------------------------------------
  *              - CSS reset (margin, padding, box-sizing)
  body           - Centered flex layout, Arial font, white background
  .container     - Max width 500px, centered content
  img            - Circular 120x120 images
  h1             - Spacing below title
  .about         - Intro paragraph spacing and line height
  .links         - Vertical flex layout for nav buttons
  .link-button   - Blue button-style navigation links

MENU ITEMS (fictional)
----------------------
1. Cosmic Margherita Pizza  - $14.99
2. Nebula Pasta Primavera   - $12.49
3. Meteor Burger            - $13.99

HOW TO VIEW
-----------
Open restaurant_menu.html in any modern web browser (Chrome, Firefox,
Edge, Safari). Double-click the file or drag it into a browser window.

CUSTOMIZATION
-------------
- Change the footer name to your Codédex username.
- Swap Unsplash URLs for your own image files in the same folder.
- Update prices and descriptions in the <article> blocks and form labels.
