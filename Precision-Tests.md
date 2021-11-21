The following component provides macros to perform precision tests between floating-point values.

Precision comparisons are, by default, handled by the `tts::ulp_distance`, `tts::relative_distance`
or `tts::absolute_distance` overloads.

To use those macros, include the `tts/tts.hpp` file.

# TTS_ABSOLUTE_EQUAL

## Synopsis:
**Required header:** `#include <tts/tts.hpp>`
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
#define TTS_ABSOLUTE_EQUAL(LHS,RHS,X, ...)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## Definition

Checks if the absolute distance between `LHS` and `RHS` is less or equal to `X`.
This comparison is performed by using the proper `tts::absolute_distance` overload
[customizable per the following protocol](https://github.com/jfalcou/tts/wiki/Customization-Points#custom-absolute-comparison).

**Parameters:**
  + `LHS`, `RHS`:  Expressions to compare.
  + `X`:  Maximal absolute distance acceptable for passing the test
  + `...`: Optional tag. If equals to `REQUIRED`, this test will stop the program if it fails.

**Example:**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
#define TTS_MAIN
#include <tts/tts.hpp>

TTS_CASE("Absolute distance")
{
  TTS_ABSOLUTE_EQUAL(-2.  , 2.f  , 4.);
  TTS_ABSOLUTE_EQUAL('A'  , 80LL , 15, REQUIRED);
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# TTS_ABSOLUTE_EQUAL

## Synopsis:
**Required header:** `#include <tts/tts.hpp>`
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
#define TTS_ABSOLUTE_EQUAL(LHS,RHS,X, ...)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## Definition

Checks if the absolute distance between `LHS` and `RHS` is less or equal to `X`.
This comparison is performed by using the proper `tts::absolute_distance` overload
[customizable per the following protocol](https://github.com/jfalcou/tts/wiki/Customization-Points#custom-absolute-comparison).

**Parameters:**
  + `LHS`, `RHS`:  Expressions to compare.
  + `X`:  Maximal absolute distance acceptable for passing the test
  + `...`: Optional tag. If equals to `REQUIRED`, this test will stop the program if it fails.

**Example:**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
#define TTS_MAIN
#include <tts/tts.hpp>

TTS_CASE("Absolute distance")
{
  TTS_ABSOLUTE_EQUAL(-2.  , 2.f  , 4.);
  TTS_ABSOLUTE_EQUAL('A'  , 80LL , 15, REQUIRED);
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
