# Custom Display
By default, whenever **TTS** needs to display a value in a report, it uses `std::to_string` or, in
the case of sequence-like types, a sequence of calls to `std::to_string`. In case no overload
for `std::to_string` exists for a given type, a string will be built from the type name and its
instance's address.

In the case a given type needs to be displayed in a specific manner, **TTS** allows to overload the
`to_string` in the type's namespace and will use it if it is present.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  struct ratio { int n,d; };

  std::string to_string(ratio const& b) { return std::to_string(n) + "/" + std::to_string(d); }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If needed, one can delegates a part of this string construction to the **TTS** internal string

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  template<typename T> struct box { T value; };

  template<typename T>
  std::string to_string(box<T> const& b) { return "box<" + tts::as_string(b.value) + ">"; }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Custom Equality Comparison
**TTS** uses `operator==` to build all its equality-based checks. If needed, one can specialize a
`compare_equal` function in a type's namespace to let **TTS** use special comparison scheme.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  template<typename T> struct box { T value; };

  template<typename T>
  bool compare_equal(box<T> const& l, box<T> const& r)
  {
    return l.value == r.value;
  }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Custom Ordering
**TTS** uses `operator<` to build all its ordering-based checks. If needed, one can specialize a
`compare_less` function in a type's namespace to let **TTS** use special comparison scheme.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  template<typename T> struct box { T value; };

  template<typename T>
  bool compare_less(box<T> const& l, box<T> const& r)
  {
    return l.value < r.value;
  }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Custom ULP Comparison
**TTS** uses its `ulp_distance` function to perform all ULP checks. If needed, one can specialize
this function in the `tts` namespace to let **TTS** use special ULP comparison scheme. As usual,
one can also reuse the pre-existing `tts::ulp_distance` to implement their own.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  struct ratio { int n,d; };
}

namespace tts
{
  double ulp_distance(sample::ratio const &a, sample::ratio const &b)
  {
    auto ra = static_cast<double>(a.n) / a.d;
    auto rb = static_cast<double>(b.n) / b.d;

    return tts::ulp_distance(ra,rb);
  }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Custom Relative Comparison
**TTS** uses its `relative_distance` function to perform all relative precision checks. If needed,
one can specialize this function in the `tts` namespace to let **TTS** use special relative precision
 scheme. As usual, one can also reuse the pre-existing `tts::relative_distance` to implement their own.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  struct ratio { int n,d; };
}

namespace tts
{
  double relative_distance(sample::ratio const &a, sample::ratio const &b)
  {
    return tts::relative_distance( a.n*b.d , b.n*a.d );
  }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Custom Absolute Comparison
**TTS** uses its `absolute_distance` function to perform all absolute precision checks. If needed,
one can specialize this function in the `tts` namespace to let **TTS** use special absolute precision
 scheme. As usual, one can also reuse the pre-existing `tts::absolute_distance` to implement their own.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ c++
namespace sample
{
  struct ratio { int n,d; };
}

namespace tts
{
  double relative_distance(sample::ratio const &a, sample::ratio const &b)
  {
    return std::abs( a.n*b.d - b.n*a.d );
  }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
