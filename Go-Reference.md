#Go Reference

Not sure if the following code casts a `string` pointer to a `[]byte` pointer without memory copy...

```golang
package main

import (
	"fmt"
	"unsafe"
)

func main() {
  str := "test";
  fmt.Printf("str: %v\n", unsafe.Pointer(&str));
  var bf *[]byte;
  bf = (*[]byte)(unsafe.Pointer(&str));
  fmt.Printf("byte[]: %v\n", unsafe.Pointer(bf));
  fmt.Printf("string: %s\n", *bf)
}
```

Another approach found by [Nick](http://stackoverflow.com/questions/28551043/golang-cast-memory-to-struct).

Yet another approach found by [Nick](https://github.com/bep/gosandbox/tree/master/unsafestrings).

See [this](https://translate.google.com.tw/translate?hl=en&sl=auto&tl=en&u=http%3A%2F%2Fbepsays.com%2F2015%2F02%2F18%2Fusikre-go-peikarar%2F) link for detailed illustration.