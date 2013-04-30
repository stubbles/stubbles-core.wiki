# Installation

In your application or dependent library root directory, create a _composer.json_ file. In case you are not familiar with [Composer](http://getcomposer.org/), see [composer.json Schema](http://getcomposer.org/doc/04-schema.md).

In the _requirements_ section, add the following dependency:

    "stubbles/core": "$VERSION"

with _$VERSION_ being one of the versions available at [Packagist](http://packagist.org/packages/stubbles/core).

> _Applies to versions < 2.2.0 only_
> 
> In the _scripts_ section, add the following scripts:
> 
>     "post-install-cmd": "org\\stubbles\\scripts\\ComposerScripts::postInstall",
>     "post-update-cmd": "org\\stubbles\\scripts\\ComposerScripts::postUpdate"


Run Composer to get Stubbles Core:

    php composer.phar install

After that you should find a directory `cache` in your application root. You should set your SCM to ignore it.
