## Installing

It is assumed that the user is using composer to manage their PHP library dependencies.

Once you have composer installed, you can add this library as a dependency in your projects and let composer download the source code and generating the Autoloader.

`composer.json`
    `"require": {`
        `"vamsiikrishna/html-to-bbcode": "dev-master"`
    `}`
`}`

Please check out https://getcomposer.org/doc/00-intro.md  

Composer installation is as simple as downloading a single composer.phar file ( wget, curl etc ).
you can also install it via the instructions that composer offers on their website , which just uses PHP.

## Configuring the converter

Pass an array with the settings => value pairs to the constructor:

`$bbcode = new Vamsi\HTMLToBBCode\HtmlConverter(array('strip_tags' => TRUE));`