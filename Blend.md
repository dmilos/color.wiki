# Blend


Blend two color by respecting their alpha channels:

```c++
  ::color::rgba<double> a{ ::color::constant::orange_t{} };
  ::color::rgba<double> b{ ::color::constant::lime_t{} };
  ::color::rgba<double> r;

  ::color::set::alpha( a, 0.5 );
  ::color::set::alpha( b, 0.25 );

  // first argument is result
  ::color::operation::blend( r, a, b );

  // return result
  r = ::color::operation::blend( a, b );
```