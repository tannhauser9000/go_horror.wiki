For `*mgo.Session`, [Gustavo](http://stackoverflow.com/questions/26574594/best-practice-to-maintain-a-mgo-session) suggested the following usage for session management:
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

However, `(*mgo.Session).Copy()` returns a new `(*mgo.Session)`, which requires the MongoDB server to hold additional stack for the specific session.

As a result, it downgrades the throughput and makes my service unable to contact the MongoDB.

If the `mgo.DialInfo` will not change over the lifecycle of you program, I suggest the following approach...
```
type MgoPool struct {
  index *pool.IndexPoolWrapper;
  mgo []*Mgo;
}

type Mgo struct {
  session *mgo.Session;
  index int;
}

var mp MgoPool;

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
```

and use the following code to access MongoDB...

```
func some_function() () {
  m := GetMgo();
  defer m.FreeMgo()
  session := (*m).session;
  /* do your query here */
}
```