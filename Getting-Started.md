Unit Tests are usually gathered into **scenarios** in which a specific behavior of a software component is tested. Such scenarios are usually isolated into different executables. Each scenario is decomposed into **test suites**, i.e a group of related tests verifying that the current scenario is correctly serviced by the software component. Test suites are themselves composed of at least one test case.

With **TTS**, this decomposition (scenario/suite/test) is supported by various macro. 

Let's dive into the detail and how **TTS** manage and report tests.

# Specify a Test Case

Test cases are functions performing repeatable, minimal operations able to unambiguously capture a function or class behavior and assess its correctness. In **TTS**, a test case can be defined either as:

  * a single function defined by the [`TTS_CASE`](reference.html#scenariodefinition/tts_case) macro.
    In this case, the test function will be run and proceed to every test it contains.

  * a family of functions generated from a template function and a sequence of types
    via the [`TTS_CASE_TPL`](reference.html#scenariodefinition/tts_case_tpl) macro. Inside the test case itself, the template
    type is accessible through the template parameter `T`.

In both cases, the test case is defined with a unique string description. Additionally, good
testing practices recommend having fine grain test cases to simplify test management.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
#define TTS_MAIN
#include <tts/tts.hpp>

TTS_CASE( "Make a simple test suite" )
{
  // This test case is empty and thus will be reported as invalid
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Notice the `#define TTS_MAIN` line. This is used to notify **TTS** that the current translation unit will contain the **TTS** main entry point. You can use **TTS** in multiple translation units but only one of them must have the `TTS_MAIN` macro enabled.

After compiling and launching the test, you should end up with the following output:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ bash
$ ./my_test
[I] - Make a simple test suite
--------------------------------------------------------------------------------
Results: 1 test - 0/1 success - 0/0 failure - 1/0 invalid
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

