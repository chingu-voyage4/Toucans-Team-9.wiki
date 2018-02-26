# **Index**

Our purpose is to clone a website (Landing Page), just the layout/idea, and we MUST change everything else. 
Here, you will find some helpful tips to make the code simple and clean. Please be sure you read it.  
**REMEMBER:** Make your code readable, for the remaining future. Remember it's important in a few years you can read your code and understand it, like now.
  
# **Our Stack**
we will use this:

* HTML5
* CSS3:
  * Grid
  * Flexbox
  * Bootstrap (if needed)
* JavaScript:
  * JQuery
  * Vanilla 

## **Specific Coding Standards:**
**HTML:**
* All styles, must be in the CSS file. No `<style>` tag in the HTML;
* All Javascript, must be in the JS file. No `<script>` tag in the HTML;
* Every big section should be separated by the following tags: 
`<header> <section> <article> <footer>` and so on;
* Id should be simple and small:
`<div id="box_green">` not `<div id="box_green_left_down_go_and_again>"` just keep simple;
* Class should be simple and small too: 
`<div class="box_green">` not `<div class="box_green_left_down_go_and_again>"`;
* write comments before big sections, and name it with your name if you are the one who did it:
`<!--SECTION NAME, made by NAME-->`;
* Small sections wrote just the name of it `<!--section name-->`;

**CSS:**
* NEVER, EVER use id tags, for styling in CSS, for that use only class tags; 
* The main purpose of creating a class, it's to use for style in CSS;
* Again, make comments using `/**NAME OF THE SECTION**/`for dividing big sections like headers, navbar, footer, etc.

**Javascript**
* Don't repeat your self. Don't repeat variables;
* All variable and function declarations should be in camel case; 
* All functions must have comments saying the purpose of it:
 `//add animation to header when mouse hover in it`;
* All functions must have comments explaining the steps, that not are easily understood;

**GITHUB**
* Every time you make a change, commit messages are useful and helpful to explain the change;
* You only work in Dev branch;  