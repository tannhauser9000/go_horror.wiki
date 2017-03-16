After a period of testing, my final approach in [[Go Mgo]] can lead to unstable link between my application and MongoDB.

So I combine the two approaches in [[Go Mgo]] and my service works just fine now, keep tracing...

```golang
package mgoutil;
/* mgo pool structure */
type MgoPool struct {
  index *pool.IndexPoolWrapper;
  mgo []*Mgo;
}

/* (*mgo).Session wrapper */
type Mgo struct {
  session *mgo.Session;
  raw_session *mgo.Session;
  index int;
}

/* options for built-in "flag" package */
type options struct {
  mpool int;
}

/* global resource pool of (*mgo).Session wrapper */
var mp MgoPool;
var opts options;

/* initiator of "flag" package */
func init() {
  flag.IntVar(&opts.mpool, "mpool", 10, "size of MongoDB client pool");
  flag.StringVar(&opts.mgo, "mgo", "", "addr:ip of the target MongoDB, separated by comma");
}

/* initialize session pool */
func init_mgo_pool() (error) {
  mp.index = &pool.IndexPoolWrapper{};
  mp.index.InitIndexPool(opts.mpool);
  mp.mgo = make([]*Mgo, opts.mpool);
  var err error;
  for i := 0; i < opts.mpool; i++ {
    mp.mgo[i] = &Mgo{};
    (*mp.mgo[i]).raw_session, err = init_db_client();
    (*mp.mgo[i]).index = i;
    if err != nil {
      log.Printf("[init_mgo_pool] failed to connect to DB: %s\n", err.Error());
    }
  }
  return err;
}

/* initialize session */
func init_db_client() (*mgo.Session, error) {
  srv := strings.Split(opts.mgo, ",");
  return mgo.DialWithInfo(&mgo.DialInfo {
    /* fill up your DialInfo here */
  });
}

/* get Mgo */
func GetMgo() (*Mgo) {
  index := mp.index.GetIndex();
  if (*mp.mgo[index]).index != index {
    fmt.Printf("index dismatch: %d != %d\n", (*mp.mgo[index]).index, index);
  }
  (*mp.mgo[index]).index = index;
  (*mp.mgo[index]).session = (*mp.mgo[index]).raw_session.Clone();
  return mp.mgo[index];
}

/* free Mgo */
func (m *Mgo) FreeMgo() {
  (*m).session.Close();
  mp.index.FreeIndex((*m).index);
  return;
}

/* get a *mgo.Session */
func (m *Mgo) GetSession() (*mgo.Session) {
  return (*m).session;
}
```
