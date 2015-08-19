ITResult is an interface describing the required properties needed to process the result of a test.  At minimum, an ITResult implementation needs a concept of a boolean status (to denote whether the test passed or failed), and a String message to describe the test result.

The following concrete classes are provided in jinteg
* ITPass: Reference implementation of a passing test.  getStatus() is always true, and the default message is blank. The ITPass(String) constructor can be used to customize the message.
* ITFail: Reference implementation of a failing test.  getStatus() is always false, and the default message is blank. The ITFail(String) constructor can be used to customize the message.