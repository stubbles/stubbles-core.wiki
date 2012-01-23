# Default implementations

Very often you only use one concrete implementation of an interface in your application and only added the interface or abstract class to make dependent classes better testable. To avoid having to bind all of your interfaces to the concrete implementations you may specify a default implementation which will be used. To achieve this, add the `@ImplementedBy` annotation to your interface.

    /**
     * All Persons should be bound to the class Schst unless Person is bound
     *
     * @ImplementedBy(Schst.class)
     */
    interface Person {
        public function sayHello();
    }


    $person = $injector->getInstance('Person'); // $person is now an instance of Schst

It should be noted though, that once a specific binding for `Person` is added to the binder that the annotation is not considered anymore:

    $binder->bind('Person')->to('Mikey);
    $person = $binder->getInjector()->getInstance('Person');

In this example, `$person` is now an instance of `Mikey` and not of `Schst` - the explicit binding overruled the annotated binding.