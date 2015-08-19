This is an abstract base class designed to be extended by concrete classes containing one or more methods to run as an integration test.

The heart of this class is the *run* method, which introspects on the concrete class to find all suitable test methods, and runs each of them.  A suitable method is a public static method that returns a *ITResult* object. The list of methods to run is alphabetized, so they will run in the same order in each test run.

This class provides three different *run* methods, each with varying levels of configurability.

* run(class): Tests on the given class will run, but all execution will stop if a test fails or an exception is thrown.
* run(class, boolean): Same as run(class), except execution can be made to continue in the case of a test failing. 
* run(class, boolean, boolean): Same as run(class, boolean), except execution can be made to continue in the case of an exception being thrown.