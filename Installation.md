# Installation

In your application or dependent library root directory, create a _composer.json_ file. In case you are not familiar with [Composer](https://github.com/composer/composer), see [composer.json Schema](https://github.com/composer/composer/blob/master/doc/04-schema.md).

In the _requirements_ section, add the following dependency:

    "stubbles/core": "$VERSION"

with _$VERSION_ being one of the versions available at [Packagist](http://packagist.org/packages/stubbles/core).

In the _scripts_ section, add the following scripts:

    "post-install-cmd": "org\\stubbles\\scripts\\ComposerScripts::postInstall",
    "post-update-cmd": "org\\stubbles\\scripts\\ComposerScripts::postUpdate"

Run Composer to get Stubbles Core:

    php composer.phar install

After that you should find a file `bootstrap.php` and a directory `cache` in your application root. You should set your SCM to ignore both. You should include this file before loading any Stubbles classes.
