#Image In-place conversion

In-place conversion of image in RGB model to HSV model

```c++
  typedef std::array< double, 3 > array3d_t; //!< Common neutral/memory representation type.
  typedef ::color::rgb<double> rgb_t;
  typedef ::color::hsv<double> hsv_t;

  std::vector< array3d_t >  image( 1000 * 1000 );

  // ---- In here fill image with RGB data ----

  // Guarantee by design of this library that ::color::ABC<double> is represented in memory only as std::array<double>
  auto r = reinterpret_cast< rgb_t *>( image.data() );
  auto h = reinterpret_cast< hsv_t *>( image.data() );

  std::transform( r, r + image.size(), h, []( rgb_t const& r ) { return hsv_t(r); } );
```