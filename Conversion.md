# Conversion

To convert from any mode/type combination use _`operator=`._

## Same model different formats.

```c++
::color::rgb<  float         >   r0;
::color::rgb<  double        >   r1;
::color::rgb<  long double   >   r2;
::color::rgb<  std::uint8_t  >   r3;
::color::rgb<  std::uint16_t >   r4;
::color::rgb<  std::uint32_t >   r5;
::color::cmy<  std::uint64_t >   r6;

r0 = r0; r0 = r1; r0 = r2; r0 = r3; r0 = r4; r0 = r5; r0 = r6;
r1 = r0; r1 = r1; r1 = r2; r1 = r3; r1 = r4; r1 = r5; r1 = r6;
r2 = r0; r2 = r1; r2 = r2; r2 = r3; r2 = r4; r2 = r5; r2 = r6;
r3 = r0; r3 = r1; r3 = r2; r3 = r3; r3 = r4; r3 = r5; r3 = r6;
r4 = r0; r4 = r1; r4 = r2; r4 = r3; r4 = r4; r4 = r5; r4 = r6;
r5 = r0; r5 = r1; r5 = r2; r5 = r3; r5 = r4; r5 = r5; r5 = r6;
r6 = r0; r6 = r1; r6 = r2; r6 = r3; r6 = r4; r6 = r5; r6 = r6;
```


## Different models different formats.
  ```c++
::color::cmy<  float          >   a0;
::color::cmyk< double         >   a1;
::color::gray< long double    >   a2;
::color::hsi<  std::uint8_t   >   a3;
::color::hsl<  std::uint16_t  >   a4;
::color::hsv<  std::uint32_t  >   a5;
::color::hwb<  std::uint64_t  >   a6;
::color::lab<   float         >   a7;
::color::LabCH< double        >   a8;
::color::lms<   long double   >   a9;
::color::luv<   std::uint8_t  >   aA;
::color::LuvCH< std::uint16_t >   aB;
::color::rgb<   std::uint32_t >   aC;
::color::xyy<   std::uint64_t >   aD;
::color::xyz<   float         >   aE;
::color::YCgCo< double        >   aF;
::color::YDbDr< long double   >   aG;
::color::yiq<   std::uint8_t  >   aH;
::color::YPbPr< std::uint16_t >   aI;
::color::yuv<   std::uint32_t >   aJ;


a0 = a0; a0 = a1; a0 = a2; a0 = a3; a0 = a4; a0 = a5; a0 = a6; a0 = a7; a0 = a8; a0 = a9; a0 = aA; a0 = aB; a0 = aC; a0 = aD; a0 = aE; a0 = aF; a0 = aG; a0 = aH; a0 = aI; a0 = aJ;
a1 = a0; a1 = a1; a1 = a2; a1 = a3; a1 = a4; a1 = a5; a1 = a6; a1 = a7; a1 = a8; a1 = a9; a1 = aA; a1 = aB; a1 = aC; a1 = aD; a1 = aE; a1 = aF; a1 = aG; a1 = aH; a1 = aI; a1 = aJ;
a2 = a0; a2 = a1; a2 = a2; a2 = a3; a2 = a4; a2 = a5; a2 = a6; a2 = a7; a2 = a8; a2 = a9; a2 = aA; a2 = aB; a2 = aC; a2 = aD; a2 = aE; a2 = aF; a2 = aG; a2 = aH; a2 = aI; a2 = aJ;
a3 = a0; a3 = a1; a3 = a2; a3 = a3; a3 = a4; a3 = a5; a3 = a6; a3 = a7; a3 = a8; a3 = a9; a3 = aA; a3 = aB; a3 = aC; a3 = aD; a3 = aE; a3 = aF; a3 = aG; a3 = aH; a3 = aI; a3 = aJ;
a4 = a0; a4 = a1; a4 = a2; a4 = a3; a4 = a4; a4 = a5; a4 = a6; a4 = a7; a4 = a8; a4 = a9; a4 = aA; a4 = aB; a4 = aC; a4 = aD; a4 = aE; a4 = aF; a4 = aG; a4 = aH; a4 = aI; a4 = aJ;
a5 = a0; a5 = a1; a5 = a2; a5 = a3; a5 = a4; a5 = a5; a5 = a6; a5 = a7; a5 = a8; a5 = a9; a5 = aA; a5 = aB; a5 = aC; a5 = aD; a5 = aE; a5 = aF; a5 = aG; a5 = aH; a5 = aI; a5 = aJ;
a6 = a0; a6 = a1; a6 = a2; a6 = a3; a6 = a4; a6 = a5; a6 = a6; a6 = a7; a6 = a8; a6 = a9; a6 = aA; a6 = aB; a6 = aC; a6 = aD; a6 = aE; a6 = aF; a6 = aG; a6 = aH; a6 = aI; a6 = aJ;
a7 = a0; a7 = a1; a7 = a2; a7 = a3; a7 = a4; a7 = a5; a7 = a6; a7 = a7; a7 = a8; a7 = a9; a7 = aA; a7 = aB; a7 = aC; a7 = aD; a7 = aE; a7 = aF; a7 = aG; a7 = aH; a7 = aI; a7 = aJ;
a8 = a0; a8 = a1; a8 = a2; a8 = a3; a8 = a4; a8 = a5; a8 = a6; a8 = a7; a8 = a8; a8 = a9; a8 = aA; a8 = aB; a8 = aC; a8 = aD; a8 = aE; a8 = aF; a8 = aG; a8 = aH; a8 = aI; a8 = aJ;
a9 = a0; a9 = a1; a9 = a2; a9 = a3; a9 = a4; a9 = a5; a9 = a6; a9 = a7; a9 = a8; a9 = a9; a9 = aA; a9 = aB; a9 = aC; a9 = aD; a9 = aE; a9 = aF; a9 = aG; a9 = aH; a9 = aI; a9 = aJ;
aA = a0; aA = a1; aA = a2; aA = a3; aA = a4; aA = a5; aA = a6; aA = a7; aA = a8; aA = a9; aA = aA; aA = aB; aA = aC; aA = aD; aA = aE; aA = aF; aA = aG; aA = aH; aA = aI; aA = aJ;
aB = a0; aB = a1; aB = a2; aB = a3; aB = a4; aB = a5; aB = a6; aB = a7; aB = a8; aB = a9; aB = aA; aB = aB; aB = aC; aB = aD; aB = aE; aB = aF; aB = aG; aB = aH; aB = aI; aB = aJ;
aC = a0; aC = a1; aC = a2; aC = a3; aC = a4; aC = a5; aC = a6; aC = a7; aC = a8; aC = a9; aC = aA; aC = aB; aC = aC; aC = aD; aC = aE; aC = aF; aC = aG; aC = aH; aC = aI; aC = aJ;
aD = a0; aD = a1; aD = a2; aD = a3; aD = a4; aD = a5; aD = a6; aD = a7; aD = a8; aD = a9; aD = aA; aD = aB; aD = aC; aD = aD; aD = aE; aD = aF; aD = aG; aD = aH; aD = aI; aD = aJ;
aE = a0; aE = a1; aE = a2; aE = a3; aE = a4; aE = a5; aE = a6; aE = a7; aE = a8; aE = a9; aE = aA; aE = aB; aE = aC; aE = aD; aE = aE; aE = aF; aE = aG; aE = aH; aE = aI; aE = aJ;
aF = a0; aF = a1; aF = a2; aF = a3; aF = a4; aF = a5; aF = a6; aF = a7; aF = a8; aF = a9; aF = aA; aF = aB; aF = aC; aF = aD; aF = aE; aF = aF; aF = aG; aF = aH; aF = aI; aF = aJ;
aG = a0; aG = a1; aG = a2; aG = a3; aG = a4; aG = a5; aG = a6; aG = a7; aG = a8; aG = a9; aG = aA; aG = aB; aG = aC; aG = aD; aG = aE; aG = aF; aG = aG; aG = aH; aG = aI; aG = aJ;
aH = a0; aH = a1; aH = a2; aH = a3; aH = a4; aH = a5; aH = a6; aH = a7; aH = a8; aH = a9; aH = aA; aH = aB; aH = aC; aH = aD; aH = aE; aH = aF; aH = aG; aH = aH; aH = aI; aH = aJ;
aI = a0; aI = a1; aI = a2; aI = a3; aI = a4; aI = a5; aI = a6; aI = a7; aI = a8; aI = a9; aI = aA; aI = aB; aI = aC; aI = aD; aI = aE; aI = aF; aI = aG; aI = aH; aI = aI; aI = aJ;
aJ = a0; aJ = a1; aJ = a2; aJ = a3; aJ = a4; aJ = a5; aJ = a6; aJ = a7; aJ = a8; aJ = a9; aJ = aA; aJ = aB; aJ = aC; aJ = aD; aJ = aE; aJ = aF; aJ = aG; aJ = aH; aJ = aI; aJ = aJ;
  ```
