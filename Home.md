Welcome to the SpfPhp wiki!

SpfPhp is a library to easily integrate existing PHP sites or a standard knowledge of HTML with [YouTube's SPF.js library](//github.com/youtube/spfjs) for implementing dynamic page loading in Javascript via progressive enhancement.

Much of what is true about SPF.js also applies to SpfPhp. [Make sure you understand how to work with it before trying this out.](https://youtube.github.io/spfjs/documentation/)

That said, SpfPhp tries to be as user-friendly as possible, allowing interaction through simple progressive enhancement of HTML via the addition of attributes.

# Example

```php
<?php
SpfPhp::beginCapture();

?>
<html>
    <head>
        <title>Example</title>
    </head>
    <body>
        <div id="content" x-spfphp-capture>Hello world!</div>
    </body>
</html>
<?php

// Then tell SpfPhp we need it
SpfPhp::autoRender();
```