
Blank image with gray:

``` c++
  std::vector< std::array< std::uint8_t, 3 > >  image( 1000 * 1000 );
  memset ( image.data(), 0x80 , 3 * image.size() );
  ::color::rgb< std::uint8_t > *r = reinterpret_cast< ::color::rgb< std::uint8_t > * >( image.data() );
```

By design of `::color::rgb< std::uint8_t >` it is guarantee that this type store ONLY three consecutive `std::uint8_t` in memory so above reinterpret_cast is safe to perform.