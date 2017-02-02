#Go Interface

My colleague (Nick Chen) encountered a phenomena to be noted:

If you have a function as follows:

```golang
func test_func(in interface{}) {
  ...
}
```

GoLang will not complain if you feed `*interface{}` to `test_func`, and it might cause unexpected result...