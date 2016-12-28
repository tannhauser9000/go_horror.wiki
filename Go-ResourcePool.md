Back to the GOOD old days...

During my first try of go, I didn't realize that beyond the easy access of golang API, lurks a twisted beast, a beast so called *GarbageCollection*...

As a result, I got lots of memory leakage after my program runs for sometime.

Thus, the old dog of resource poll comes to save my day once again...

```
package pool;
/* index pool */
type IndexPoolWrapper struct {
  size int;
  index chan int;
}

func (p *IndexPoolWrapper) InitIndexPool(size int) {
  p.index = make(chan int, size);
  for i := 0; i < size; i++ {
    p.index <- i;
  }
  p.size = size;
  return;
}

func (p *IndexPoolWrapper) GetIndex() (int) {
  return <- p.index;
}

func (p *IndexPoolWrapper) FreeIndex(index int) {
  p.index <- index;
}
```

And...
```
import "pool";

type resource_pool struct {
  index *pool.IndexPoolWrapper{};
  resources []*resource;
}

type Resource struct {
  index int;
  /* per task/request resource share, such as slices, connections, etc. */
}

var rp resource_pool;

func init_resources (size int) {
  rp.index = &pool.IndexPoolWrapper{};
  rp.resources = make([]*resource, size);
  for i := 0; i < size; i++ {
    rp.resources[i] = new_resource();
    (*rp.resources[i]).index = i;
  }
}

func new_resource () (*Resource) {
  rc := &Resource{};
  /* initialization */
  return rc;
}

func GetResource() (*Resource) {
  index := rp.index.GetIndex();
  if index != (*rp.resources[index]).index {
    /* print some logs */
    (*rp.resources[index]).index = index;
  }
  return rp.resources[index];
}

func (rc *Resource) FreeResource() {
  rp.index.FreeIndex((*rc).index);
}
```