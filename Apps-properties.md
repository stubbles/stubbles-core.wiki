# Apps and properties

## Introduction

When you build an application it can be useful to allow certain things to be configurable. That could be pathes where files are stored, or specific settings that influence how the application behaves or what it does. That's where the properties binding module comes into play. In your app class, it can easily be added to the list of bindings:

    namespace example;
    use net\stubbles\ioc\App;
    class MyApplication extends App
    {
        /**
         * returns a list of binding modules used to wire the object graph
         *
         * @param   string  $projectPath
         * @return  array
         */
        public static function __bindings($projectPath)
        {
            return array(self::createPropertiesBindingModule($projectPath),
                         new example\StuffRequiredForApplicationBindingModule(),
                         'example\\other\\MoreStuffBindingModule'
            );
        }
    }

Here the call to `self::createPropertiesBindingModule($projectPath)` initializes the properties binding module with the project path.


## Properties

Properties are useful to configure application settings. That could be database connection settings, enabling or disabling certain features, or other things that are useful to do via simple configuration files. The properties binding module supports that by reading a file _path/to/your/project/config/config.ini_ and to add a binding for properties which allows other classes in the application to get those properties injected.

There are two ways to get the properties from this file injected: either by receiving an instance of `net\stubbles\lang\Properties` or by receiving single property values.

### Instance of `net\stubbles\lang\Properties`

To get access to all property values, the class should declare a dependency to `net\stubbles\lang\Properties` named _config_:

    namespace example;
    use net\stubbles\lang\BaseObject;
    use net\stubbles\lang\Properties;
    class Example extends BaseObject
    {
        /**
         * @type  Properties
         */
        private $properties;
        
        /**
         * constructor
         *
         * @param  Properties  $properties
         * @Inject
         * @Named('config')
         */
        public function __construct(Properties $properties)
        {
            $this->properties = $properties;
        }

        ... useful methods to do something ...
    }

Now the class has access to all properties via the `net\stubbles\lang\Properties` instance. See [[Properties]] for details on how to access single values.

### Receiving single property values

If you require a single property value only it might be too much to receive a whole `net\stubbles\lang\Properties` instance. Instead you want the single value only. This could be done by using constants:


    namespace example;
    use net\stubbles\lang\BaseObject;
    class AnotherExample extends BaseObject
    {
        /**
         * @type  string
         */
        private $roland;
        
        /**
         * constructor
         *
         * @param  string  $roland
         * @Inject
         * @Named('example.roland')
         */
        public function __construct($roland)
        {
            $this->roland = $roland;
        }

        ... useful methods to do something ...
    }

Here, the configuration value _example.some.setting_ will be injected. However, it must be in the _config_ section of the _path/to/your/project/config/config.ini_ file:

    [config]
    example.roland = "TB 303"

Please note that only properties in the _config_ section of the file are available for injection. For configurations in any other section you need to use the instance as described above.


## Pathes as properties

Often, it is also useful to get pathes injected so that they are not fixed within classes, which makes them hard to test or even impossible to use on another system when those pathes are not only fixed but also global and not relative.

By default, the properties binding module will provide constants for three different pathes:

 * cache, _net.stubbles.cache.path_, pointing to _$projectPath/cache_
 * config, _net.stubbles.config.path_, pointing to _$projectPath/config_
 * log, _net.stubbles.log.path_, pointing to _$projectPath/log_

You can add more pathes using the `addPathType()` method:


    namespace example;
    use net\stubbles\ioc\App;
    class MyApplication extends App
    {
        /**
         * returns a list of binding modules used to wire the object graph
         *
         * @param   string  $projectPath
         * @return  array
         */
        public static function __bindings($projectPath)
        {
            return array(self::createPropertiesBindingModule($projectPath)
                             ->addPathType('docroot'),
                         new example\StuffRequiredForApplicationBindingModule(),
                         'example\\other\\MoreStuffBindingModule'
            );
        }
    }

Now, a path pointing to _$projectPath/docroot_ becomes available for injection using the _net.stubbles.docroot.path_ constant.
