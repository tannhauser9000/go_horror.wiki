I'm curious about performance of switch case and if-elif chain, so I make a little experiment, here is my result.
(Please find the tail of this article for the source code.)

```
BenchmarkSwitch0-16     2000000000               0.76 ns/op
BenchmarkSwitch1-16     2000000000               1.12 ns/op
BenchmarkSwitch2-16     2000000000               0.81 ns/op
BenchmarkSwitch3-16     2000000000               0.72 ns/op
BenchmarkSwitch4-16     2000000000               1.22 ns/op
BenchmarkSwitch5-16     2000000000               1.20 ns/op
BenchmarkSwitch6-16     2000000000               1.27 ns/op
BenchmarkSwitch7-16     2000000000               1.25 ns/op
BenchmarkSwitch8-16     2000000000               1.36 ns/op
BenchmarkSwitch9-16     2000000000               1.27 ns/op
BenchmarkIf0-16         2000000000               0.39 ns/op
BenchmarkIf1-16         2000000000               0.34 ns/op
BenchmarkIf2-16         2000000000               0.42 ns/op
BenchmarkIf3-16         2000000000               0.37 ns/op
BenchmarkIf4-16         2000000000               0.37 ns/op
BenchmarkIf5-16         2000000000               0.33 ns/op
BenchmarkIf6-16         2000000000               0.40 ns/op
BenchmarkIf7-16         2000000000               0.36 ns/op
BenchmarkIf8-16         2000000000               0.36 ns/op
BenchmarkIf9-16         2000000000               0.35 ns/op
BenchmarkElif0-16       2000000000               0.51 ns/op
BenchmarkElif1-16       2000000000               1.15 ns/op
BenchmarkElif2-16       2000000000               1.12 ns/op
BenchmarkElif3-16       2000000000               1.12 ns/op
BenchmarkElif4-16       2000000000               1.11 ns/op
BenchmarkElif5-16       2000000000               1.48 ns/op
BenchmarkElif6-16       2000000000               1.64 ns/op
BenchmarkElif7-16       2000000000               1.71 ns/op
BenchmarkElif8-16       2000000000               1.98 ns/op
BenchmarkElif9-16       2000000000               1.89 ns/op
BenchmarkElse0-16       2000000000               0.49 ns/op
BenchmarkElse1-16       2000000000               1.29 ns/op
BenchmarkElse2-16       2000000000               1.33 ns/op
BenchmarkElse3-16       2000000000               1.12 ns/op
BenchmarkElse4-16       2000000000               1.03 ns/op
BenchmarkElse5-16       2000000000               1.20 ns/op
BenchmarkElse6-16       2000000000               1.51 ns/op
BenchmarkElse7-16       2000000000               1.67 ns/op
BenchmarkElse8-16       1000000000               1.78 ns/op
BenchmarkElse9-16       1000000000               1.98 ns/op
```

After a few tries, I find out the major performance issue occurs at nested structure such as `else if` statement while `if else` statement is ok.
So... try staying away from `if else if else if else if else ` chain... :p

BTW, according to [[Josh](https://groups.google.com/forum/#!topic/golang-nuts/wILXHTBdEig)] and [[Laurel](http://stackoverflow.com/questions/6805026/is-switch-faster-than-if)], modern compiler seems to compile switch case into jump table with complexity `O(log N)` (binary search).

```golang
package main;

import "testing";

func bench_switch(b *testing.B, in int) {
  m := 0;
  for i := 0; i < b.N; i++ {
    switch in {
    case 0:
      m++;
    case 1:
      m++;
    case 2:
      m++;
    case 3:
      m++;
    case 4:
      m++;
    case 5:
      m++;
    case 6:
      m++;
    case 7:
      m++;
    case 8:
      m++;
    default:
      m++;
    }
  }
}

func bench_if(b *testing.B, in int) {
  m := 0;
  for i := 0; i < b.N; i++ {
    if in == 0 {
      m++;
    }
    if in == 1 {
      m++;
    }
    if in == 2 {
      m++;
    }
    if in == 3 {
      m++;
    }
    if in == 4 {
      m++;
    }
    if in == 5 {
      m++;
    }
    if in == 6 {
      m++;
    }
    if in == 7 {
      m++;
    }
    if in == 8 {
      m++;
    } else {
      m++;
    }
  }
}

func bench_else(b *testing.B, in int) {
  m := 0;
  for i := 0; i < b.N; i++ {
    if in == 0 {
      m++;
    } else {
      if in == 1 {
        m++;
      } else {
        if in == 2 {
          m++;
        } else {
          if in == 3 {
            m++;
          } else {
            if in == 4 {
              m++;
            } else {
              if in == 5 {
                m++;
              } else {
                if in == 6 {
                  m++;
                } else {
                  if in == 7 {
                    m++;
                  } else {
                    if in == 8 {
                      m++;
                    } else {
                      m++;
                    }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}

func bench_elif(b *testing.B, in int) {
  m := 0;
  for i := 0; i < b.N; i++ {
    if in == 0 {
      m++;
    } else if in == 1 {
      m++;
    } else if in == 2 {
      m++;
    } else if in == 3 {
      m++;
    } else if in == 4 {
      m++;
    } else if in == 5 {
      m++;
    } else if in == 6 {
      m++;
    } else if in == 7 {
      m++;
    } else if in == 8 {
      m++;
    } else {
      m++;
    }
  }
}

func BenchmarkSwitch0(b *testing.B) {
  bench_switch(b, 0);
}

func BenchmarkSwitch1(b *testing.B) {
  bench_switch(b, 1);
}

func BenchmarkSwitch2(b *testing.B) {
  bench_switch(b, 2);
}

func BenchmarkSwitch3(b *testing.B) {
  bench_switch(b, 3);
}

func BenchmarkSwitch4(b *testing.B) {
  bench_switch(b, 4);
}

func BenchmarkSwitch5(b *testing.B) {
  bench_switch(b, 5);
}

func BenchmarkSwitch6(b *testing.B) {
  bench_switch(b, 6);
}

func BenchmarkSwitch7(b *testing.B) {
  bench_switch(b, 7);
}

func BenchmarkSwitch8(b *testing.B) {
  bench_switch(b, 8);
}

func BenchmarkSwitch9(b *testing.B) {
  bench_switch(b, 9);
}

func BenchmarkIf0(b *testing.B) {
  bench_if(b, 0);
}

func BenchmarkIf1(b *testing.B) {
  bench_if(b, 1);
}

func BenchmarkIf2(b *testing.B) {
  bench_if(b, 2);
}

func BenchmarkIf3(b *testing.B) {
  bench_if(b, 3);
}

func BenchmarkIf4(b *testing.B) {
  bench_if(b, 4);
}

func BenchmarkIf5(b *testing.B) {
  bench_if(b, 5);
}

func BenchmarkIf6(b *testing.B) {
  bench_if(b, 6);
}

func BenchmarkIf7(b *testing.B) {
  bench_if(b, 7);
}

func BenchmarkIf8(b *testing.B) {
  bench_if(b, 8);
}

func BenchmarkIf9(b *testing.B) {
  bench_if(b, 9);
}

func BenchmarkElif0(b *testing.B) {
  bench_elif(b, 0);
}

func BenchmarkElif1(b *testing.B) {
  bench_elif(b, 1);
}

func BenchmarkElif2(b *testing.B) {
  bench_elif(b, 2);
}

func BenchmarkElif3(b *testing.B) {
  bench_elif(b, 3);
}

func BenchmarkElif4(b *testing.B) {
  bench_elif(b, 4);
}

func BenchmarkElif5(b *testing.B) {
  bench_elif(b, 5);
}

func BenchmarkElif6(b *testing.B) {
  bench_elif(b, 6);
}

func BenchmarkElif7(b *testing.B) {
  bench_elif(b, 7);
}

func BenchmarkElif8(b *testing.B) {
  bench_elif(b, 8);
}

func BenchmarkElif9(b *testing.B) {
  bench_elif(b, 9);
}

func BenchmarkElse0(b *testing.B) {
  bench_else(b, 0);
}

func BenchmarkElse1(b *testing.B) {
  bench_else(b, 1);
}

func BenchmarkElse2(b *testing.B) {
  bench_else(b, 2);
}

func BenchmarkElse3(b *testing.B) {
  bench_else(b, 3);
}

func BenchmarkElse4(b *testing.B) {
  bench_else(b, 4);
}

func BenchmarkElse5(b *testing.B) {
  bench_else(b, 5);
}

func BenchmarkElse6(b *testing.B) {
  bench_else(b, 6);
}

func BenchmarkElse7(b *testing.B) {
  bench_else(b, 7);
}

func BenchmarkElse8(b *testing.B) {
  bench_else(b, 8);
}

func BenchmarkElse9(b *testing.B) {
  bench_else(b, 9);
}

```