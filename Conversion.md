# Conversion

All conversions use `operator=`.

Example:
  ```c++
    color::cmy<float>          c;
    color::hsl<std::uint32_t>  h{ ::color:;constant::red{} };
    c = h;
  ```
  ```c++
    color::yiq<float>          y;
    color::cmyk<std::uint32_t>  ck{ ::color:;constant::red{} };
    y = ck;
  ```
