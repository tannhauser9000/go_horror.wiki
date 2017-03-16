###Updated document can be find here: [[Go Mgo - 2]].

For `*mgo.Session`, [Gustavo](http://stackoverflow.com/questions/26574594/best-practice-to-maintain-a-mgo-session) suggested the following usage for connection management:
```
type DataStore struct {
    session *mgo.Session
}

func (s *WebSite) dataStore() *DataStore {
    return &DataStore{s.session.Copy()}
}    

func (s *WebSite) HandleRequest(...) {
    ds := s.dataStore()
    defer ds.Close()
}
```

However, `(*mgo).Session.Copy()` returns a new `(*mgo).Session`, it downgrades the throughput and makes my service unable to contact the MongoDB under stress test.

If the `mgo.DialInfo` ***will not change*** over the lifecycle of you program, my suggestion is the following approach adopting [[Go Resource Pool]]...
```
package mgoutil;
/* mgo pool structure */
type MgoPool struct {
  index *pool.IndexPoolWrapper;
  mgo []*Mgo;
}

/* (*mgo).Session wrapper */
type Mgo struct {
  session *mgo.Session;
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
func init_mgo_pool() {
  mp.index = &pool.IndexPoolWrapper{};
  mp.index.InitIndexPool(opts.mpool);
  mp.mgo = make([]*Mgo, opts.mpool);
  var err error;
  for i := 0; i < opts.mpool; i++ {
    mp.mgo[i] = &Mgo{};
    (*mp.mgo[i]).session, err = init_db_client();
    (*mp.mgo[i]).index = i;
    if err != nil {
      log.Printf("[init_mgo_pool] failed to connect to DB: %s\n", err.Error());
    }
  }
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
  return mp.mgo[index];
}

/* free Mgo */
func (m *Mgo) FreeMgo() {
  mp.index.FreeIndex((*m).index);
  return;
}

/* get a *mgo.Session */
func (m *Mgo) GetSession() (*mgo.Session) {
  return (*m).session;
}
```

and use the following code to access MongoDB...

```
import mgo_utils;
func some_function() () {
  m := mgo_utils.GetMgo();
  defer m.FreeMgo()
  session := (*m).GetSession();
  /* do your query here */
}
```