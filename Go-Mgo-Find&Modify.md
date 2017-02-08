`findAndModify` in `mgo` is implemented as `(*mgo.Collection).Find(interface{}).Apply(mgo.Change, interface{})`, however, if the `*mgo.Query` returned by `(*mgo.Collection).Find()` consists of multiple documents, `(*mgo.Query).Apply()` may not apply changes to all related documents... 

Take the following source code as example, the `findAndModify` will not change entire set of documents matching the finding criteria...

```golang
func do_main_logic() (error) {
  schema := map[string]*Schema{};
  err := extract_tbf(&schema);
  if err != nil {
    return err;
  }
  /* get a mongo client from my mongo client pool */
  m := mp.GetMgo();
  defer mp.FreeMgo(m);
  /* target collection to change */
  collection := "total_" + opts.date;
  c_in := (*m).Session.DB(opts.db).C(collection);
  change := &mgo.Change{
    ReturnNew: true,
    Upsert: false,
    Remove: false,
  };
  match := &bson.M{};
  res := &bson.M{};
  for _, v := range schema {
    /* some function to update target and change of findAndModify */
    update_criteria(v, match, change);
    _, err := c_in.Find(*match).Apply(*change, res);   
    if err != nil && err != mgo.ErrNotFound {
      return err;
    }
  }
  return nil;
}

```

As a result, my improvement to ensure every single matching documents are modified is as follows...

```golang
func do_main_logic() (error) {
  schema := map[string]*Schema{};
  err := extract_tbf(&schema);
  if err != nil {
    return err;
  }
  /* get a mongo client from my mongo client pool */
  m := mp.GetMgo();
  defer mp.FreeMgo(m);
  /* target collection to change */
  collection := "total_" + opts.date;
  c_in := (*m).Session.DB(opts.db).C(collection);
  change := &mgo.Change{
    ReturnNew: true,
    Upsert: false,
    Remove: false,
  };
  match := &bson.M{};
  res := &bson.M{};
  src := &bson.M{};
  for _, v := range schema {
    /* some function to update target and change of findAndModify */
    update_criteria(v, match, change);
    itr := c_in.Find(*match).Iter();
    for itr.Next(src) {
      _, err := c_in.Find(bson.M{"_id": (*src)["_id"]}).Apply(*change, res);   
      if err != nil && err != mgo.ErrNotFound {
        return err;
      }
    }
    if err := itr.Close(); err != nil {
      return err;
    }
  }
  return nil;
}
```