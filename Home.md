## Grabbing the JavaScript

#### Dynamically

For one-off use, copy the following and paste into your Firebug or Webkit console:

    var rwb = document.getElementsByTagName('body')[0];
    var rws = document.createElement('script');
    rws.src = 'https://github.com/lukes/rear-window.js/raw/master/lib/rear-window.js';
    rwb.appendChild(rws);

#### Hotlinking

Load Rear Window from this Github repository:

    <script type="text/javascript" charset="utf-8"
    src="https://github.com/lukes/rear-window.js/raw/master/lib/rear-window.js">
    </script>

Note, this is likely to be slower a bit slower than the downloading method.

## Usage

In your HTML document, or in your Firebug or Webkit console, type:

    Rear();

To initialise Rear Window. 

To start 

## Huh?

#### You have a "Native Function" variable type?

This is when the function is written in something like C, in the JavaScript engine itself, rather than is implemented in JavaScript code. To inspect these functions you'll need to view the uncompiled browser's source code.

#### I want to change some of the CSS styles

Rear Window remotely loads a CSS file into your document, but you can tell it where to look for its CSS if you want to change its styling.

    Rear({css: 'styles/myown.css'});
    Rear('my_var', {css: 'styles/myown.css'}); // initialising with a chosen variable
