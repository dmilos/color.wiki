# Conversion

All conversion use `operator=`.

Example:
  ```c++
    color::cmy<float>          c;
    color::hsl<std::uint32_t>  h{ ::color:;constant::red{}};
    c = h;
  ```