# 

## Example 
Instead of rgb you may use hsl, hsv, yiq, etc. 
```  
  typedef ::color::rgb<double> color_t; 
  color_t a = ::color::constant::orange_t{}; 
  color_t b = ::color::constant::chocolate_t{}; 
```
### CIE76
> `std::cout << ::color::operation::distance< ::color::constant::distance::CIE76_entity >( a, b ) << std::endl;`

### cie94g
> `std::cout << ::color::operation::distance< ::color::constant::distance::CIE94_graphics_entity >( a, b ) << std::endl;`

### cie94t
> `std::cout << ::color::operation::distance< ::color::constant::distance::CIE94_textile_entity >( a, b ) << std::endl;`

### CIEDE2000
> `std::cout << ::color::operation::distance< ::color::constant::distance::CIEDE2000_entity >( a, b ) << std::endl;`

### CMC1984
>  `std::cout << ::color::operation::distance< ::color::constant::distance::CMC1984_entity >( a, b, 1, 2 ) << std::endl;`

### Euclidian
> `std::cout << ::color::operation::distance< ::color::constant::distance::euclid_entity >( a, b ) << std::endl;`
