#Same Result of Random Generator...

Following source code in my program get the same `rands` every time...
```
func some_handler () {
  ...
  some_handler_1();
  ...
  some_handler_2();
  ...
}

func some_handler_1() {
  ...
  rand.Seed(time.Now().UnixNano();
  time.Sleep(time.Millisecond * time.Duration(rand.Int63n(int64(100))));
  ...
}

func some_handler_2() {
  ...
  rand.Seed(time.Now().UnixNano();
  rands := uint16(0);
  for {
    rands = uint16(rand.Int31n{int32(65536)));
    if rands != uint16(0) {
      break;
    }
  }
  ...
}
```

However, when I try to reproduce the phenomenon, I cannot do it outside of my program...
So I decided to use the following codes instead of the original ones...

```
func some_handler () {
  ...
  some_handler_1();
  ...
  some_handler_2();
  ...
}

func some_handler_1() {
  ...
  rnd := rand.New(rnd.NewSource(time.Now().UnixNano()));
  time.Sleep(time.Millisecond * time.Duration(rnd.Int63n(int64(100))));
  ...
}

func some_handler_2() {
  ...
  rnd := rand.New(rnd.NewSource(time.Now().UnixNano()));
  rands := uint16(0);
  for {
    rands = uint16(rnd.Int31n{int32(65536)));
    if rands != uint16(0) {
      break;
    }
  }
  ...
}
```

This actually solves my problem, however, the root cause remains unknown to me now...