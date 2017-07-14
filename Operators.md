# Operators

Usual arithmetic operators:


```c++
    ::color::rgb<double> a{ ::color::constant::orange_t{} };
    ::color::rgb<double> b{ ::color::constant::gold_t{} };
    ::color::rgb<double> r;

   
    r = a + b;
    r = a - b;
    r = 0.5 * b;
    r = a * 0.5;
    r = a / 0.5;
    r += a;
    r -= b;
    r /= 0.5;
    r *= 0.5;
```