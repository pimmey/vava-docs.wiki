## Code structure
The theme is using the following structure:
```html
<!DOCTYPE html>
<html>
    <head>
        <!-- meta information, stylesheets, icons, title -->
    </head>
    <body>
        <div class="navbar-fixed">
            <!-- navigation -->
        </div>
        <main>
            <!-- remaining web-site: nav, sections, modals and footer -->
        </main>
        <footer>
            <!-- footer -->
        </footer>
        <div class="curtains" id="curtains">
            <!-- the container that's being animated when changing pages -->
        </div>
        <!-- scripts go after the main container and just before the closing body tag -->
    </body>
</html>
```

## DOCTYPE and html tag
`<!DOCTYPE html>` is a way to declare your file as HTML5 and [`<html>`](https://developer.mozilla.org/en/docs/Web/HTML/Element/html) is the root of your document.

## head
The head tag includes a lot of important tags, like:
- [The HTML <meta> element](https://developer.mozilla.org/en/docs/Web/HTML/Element/meta) represents any metadata information that cannot be represented by one of the other HTML meta-related elements
- [The stylesheets](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link#Including_a_stylesheet) of Animate.css, FullPage, PagePiling and Materialize libraries, as well as Linea icons stylesheet and the main stylesheet
- Special tags to add [favicons](https://github.com/pimmey/vava-docs/wiki/09-Favicons) to the site
- The [`<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) tag

## body
Body includes all of your site elements, like navigation, main container where all the pages are gonna be loaded and footer.

## Navigation
There are two types of navigation you can use:

### Classic
```html
<nav>
    <div class="nav-wrapper">
        <div class="container">
            <div class="row">
                <div class="col s12">

                    <!-- Classic navigation, visible on desktop only-->
                    <ul class="hidden hide-on-med-and-down">
                        
                        <!-- List item containing dropdown element, notice .dropdown-button class -->
                        <li>
                            <a class="dropdown-button" data-activates="dropdown-index" data-beloworigin="true" data-hover="true">Index</a>
                        </li>

                        <!-- Normal link, without dropdown -->
                        <li>
                            <a class="ajax-link" href="#/about">About</a>
                        </li>
                    </ul>

                    <!-- Dropdown content, notice the id that matches data-activates value -->
                    <div class="dropdown-content" id="dropdown-index">
                        <ul>
                            <!-- Dropdown list item -->
                            <li>
                                <a class="index-link underline" href="index-classic-menu-light.html">Light &amp; classic</a>
                            </li>
                        </ul>
                    </div>

                    <!-- Medium/mobile slide out navigation-->
                    <ul class="side-nav" id="slide-out">

                        <!-- Side nav dropdown menu item-->
                        <li class="no-padding">
                            <ul class="collapsible collapsible-accordion">
                                <li>
                                    <!-- Dropdown header with title -->
                                    <a class="collapsible-header">Index</a>

                                    <!-- Dropdown body, containing a list of items -->
                                    <div class="collapsible-body">
                                        <ul class="collapsible-body-list">
                                            <li>
                                                <a href="index-classic-menu-light.html">Light &amp; classic</a>
                                            </li>
                                        </ul>
                                    </div>
                                </li>
                            </ul>
                        </li>

                        <!-- An ordinary side nav link item -->
                        <li>
                            <a class="ajax-link" href="#/about">About</a>
                        </li>
                    </ul>

                    <!-- Logo/brand name visible on desktop only on the right side -->
                    <span class="right hide-on-med-and-down">
                        <span class="logo">Vava</span>
                    </span>

                    <!-- Logo/brand name visible on medium screens and down on the left side -->
                    <span class="left show-on-medium-and-down hide-on-large-only">
                        <span class="logo">Vava</span>
                    </span>

                    <!-- Menu button visible on medium and smaller screens -->
                    <span class="right show-on-medium-and-down hide-on-large-only">
                        <a class="sidenav-toggle" id="sidenav-toggle" href="#" data-activates="slide-out">Menu</a>
                    </span>
                </div>
            </div>
        </div>
    </div>
</nav>
```

### Overlay
```html
<div class="navbar-fixed">
    <nav>
        <div class="nav-wrapper">
            <div class="container">
                <div class="row">
                    <div class="col s12">

                        <!-- The nav icon -->
                        <div class="nav-icon-container">
                            <div class="nav-icon"></div>
                        </div>

                        <!-- Logo/brand name-->
                        <span class="right hide-on-med-and-down">
                            <span class="logo">Vava</span>
                        </span>
                        <span class="left show-on-medium-and-down hide-on-large-only">
                            <span class="logo">Vava</span>
                        </span>
                    </div>
                </div>
            </div>
        </div>
    </nav>
</div>

<!-- Nav overlay container -->
<div class="nav-overlay" id="nav-overlay">

    <!-- Nav overlay container -->
    <div class="nav-overlay-content">
        <div class="container flow-text">
            <div class="row">
                <div class="col s12 l3 offset-l2">
                    <!-- Category title -->
                    <h3>Index</h3>

                    <!-- Category list items -->
                    <ul>
                        <li>
                            <a class="index-link underline" href="index-classic-menu-light.html">Light &amp; classic</a>
                        </li>
                    </ul>

                    <!-- Single page item -->
                    <a class="ajax-link underline" href="#/about">
                        <h3>About</h3>
                    </a>
                </div>
            </div>
        </div>
    </div>
</div>
```