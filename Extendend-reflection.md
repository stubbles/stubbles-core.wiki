# Extended Reflection

The Extended Reflection API provided by Stubbles is a layer on top of the default [ PHP reflection API](http://php.net/reflection). For nearly every existing reflection class of PHP an appropriate class exists in Stubbles:

    namespace net\stubbles\lang\reflect;
    class ReflectionFunction extends \ReflectionFunction { }
    class ReflectionParameter extends \ReflectionParameter { }
    class ReflectionMethod extends \ReflectionMethod { }
    class ReflectionClass extends \ReflectionClass { }
    class ReflectionObject extends \ReflectionObject { }
    class ReflectionPackage { }
    class ReflectionProperty extends \ReflectionProperty { }
    class ReflectionExtension extends \ReflectionExtension { }

The only class that has no complement in Stubbles is the `ReflectionException` class. All classes of the extended reflection API throw this  exception in case something goes wrong, you don't need to catch another exception.

The only class without a counterpart is the `net\stubbles\lang\reflect\ReflectionPackage` class. 

To stay within the extended reflection layer all methods that return another class of the PHP reflection API have been overloaded to return the appropriate Stubbles reflection class. E.g., if you call the `net\stubbles\lang\reflect\ReflectionClass::getMethod()` the result will be an instance of `net\stubbles\lang\reflect\ReflectionMethod`. That means if you start reflection with the Stubbles reflection API you will always stay within theses classes, if you start reflection with the default PHP implementation you will stay within the PHP classes.

Any other methods of the default PHP reflection classes remain as they are.

## Reflection via `net\stubbles\lang\reflect()`

_Available since release 3.1.0_

To provide more convenience a function `net\stubbles\lang\reflect()` is provided. It allows to reflect classes, objects and methods:

    $refClass  = net\stubbles\lang\reflect('some\interesting\UserDefinedClass'); // creates instance of net\stubbles\lang\reflect\ReflectionClass
    $refObject = net\stubbles\lang\reflect($someObjectInstance); // creates instance of net\stubbles\lang\reflect\ReflectionObject
    $refMethod = net\stubbles\lang\reflect('some\interesting\UserDefinedClass', 'aMethod'); // creates instance of net\stubbles\lang\reflect\ReflectionMethod
    $refMethod = net\stubbles\lang\reflect($someObjectInstance, 'aMethod'); // same as line before

Additionally, one can use `net\stubbles\lang\reflectConstructor()` to access the constructor of a class:

    $refMethod =  net\stubbles\lang\reflectConstructor('some\interesting\UserDefinedClass'); // same as net\stubbles\lang\reflect('some\interesting\UserDefinedClass', '__construct');
    $refMethod =  net\stubbles\lang\reflectConstructor($someObjectInstance); // same as net\stubbles\lang\reflect('some\interesting\UserDefinedClass', '__construct');

## Getting informations about annotations

The extended reflection API offers you something which the default PHP implementation does not have and probably will never have: [annotations](http://en.wikipedia.org/wiki/Annotations) (see [Java annotations](http://en.wikipedia.org/wiki/Java_annotation) for more details how to use this in a programming language). Two additional methods are provided by classes implementing the `net\stubbles\lang\reflect\annotation\Annotatable` interface:

    public function hasAnnotation($annotationName);
    public function getAnnotation($annotationName);


The first method returns `true` if the function, method, class or property has an annotation defined with the given name. The second method will return an instance of the annotation (if it does not exist or something goes wrong while creating the instance a `ReflectionException` is thrown).

The interface is implemented by `net\stubbles\lang\reflect\ReflectionFunction`, `net\stubbles\lang\reflect\ReflectionMethod`, `net\stubbles\lang\reflect\ReflectionClass`, `net\stubbles\lang\reflect\ReflectionObject`, `net\stubbles\lang\reflect\ReflectionParameter` and `net\stubbles\lang\reflect\ReflectionProperty`

[[Annotations]] Read more about annotations.


## Getting the return type of a method or a function

Both `net\stubbles\lang\reflect\ReflectionMethod` and `net\stubbles\lang\reflect\ReflectionFunction` offer a method `getReturnType()` which is capable of returning the return type of a method or function. If the return type is a class the return value is an instance of `net\stubbles\reflection\ReflectionClass`, if it is a scalar type or an array the return value is an instance of `net\stubbles\reflection\ReflectionPrimitive` and if the method does not have a return value this method returns null.

Please be aware that this is guessing from the doc block with which the method or function is documented. If the doc block is missing or incorrect the return value of this method may be wrong. This is due to missing type hints for return values in PHP itself.

## Getting methods or properties of a class by a matcher

Sometimes you find yourself in situations writing code such as

    $refClass = new net\stubbles\lang\reflect\ReflectionClass('example\MyClass');
    foreach ($refClass->getMethods() as $refMethod) {
            if ($refMethod->isPublic() === false) {
            continue;
        }
    
        if ($refMethod->isStatic() === true) {
            continue;
        }
    
        // real action here
    }

To limit the amount of such if-clauses both classes for reflecting classes, `net\stubbles\lang\reflect\ReflectionClass` and `net\stubbles\lang\reflect\ReflectionObject` offer the `getMethodsByMatcher()` and `getPropertiesByMatcher()` methods. The code from above can be rewritten using a `net\stubbles\lang\reflect\matcher\MethodMatcher` implementation:

    $refClass = new net\stubbles\lang\reflect\ReflectionClass('example\MyClass');
    foreach ($refClass->getMethodsByMatcher(new PublicNonStaticMethodMatcher()) as $refMethod) {
        // real action here
    }

For properties, the `net\stubbles\lang\reflect\matcher\PropertyMatcher` provides a similar possibility.