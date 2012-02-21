# Directory layout

Stubbles is expecting the following directory layout:

* your-application
 * cache
 * config
 * bootstrap.php

* The `cache` directory is created when you run `composer.phar` install. You should ignore it in your SCM.
* The `config` directory is the place where configuration files go. Read more about why it is recommended to put stuff there in the section about [[Apps-Properties]] Apps and Properties.
* The `bootstrap.php` file is installed and updated when new versions of Stubbles Core are installed/updated via Composer. You should ignore it in your SCM. You should include this file before loading any Stubbles classes.