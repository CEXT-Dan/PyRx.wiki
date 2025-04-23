PyRx is very similar actually, though, the intent is to be able to write, load and run quick scripts without the need to compile. The syntax is more like ObjectARX, but includes styles from both. PyRx attempts to simplify using database objects with garbage collection.

## Opening objects
While .NET style transactions are possible, the pattern of using a transaction, then upcasting is not necessary as every Database Object accepts an ObjectId in its constructor.  

Example:
```py
        ps, ss = Ed.Editor.select()
        if ps != Ed.PromptStatus.eOk:
            raise RuntimeError("Selection Error! {}: ".format(ps))

        # no cast, check the type before its opened
        for _id in ss.objectIds():
            if _id.isDerivedFrom(Db.Line.desc()):
                line = Db.Line(_id, Db.OpenMode.kForWrite)
                line.setLayer("0")

```

## Type checking and Casting 

`AcRxObject::cast` has different behavior than ARX as it does not check the type, it's merely a conversion tool. if you need type checking, use `ObjectId.isDerivedFrom` or one of these patterns 

```py
        #faster
        curve = Db.Curve(id)
        if curve.isA() == Db.Polyline.desc():
            pline = Db.Polyline.cast(curve)
            
        #slower 
        curve = Db.Curve(id)
        if curve.isKindOf(Db.Polyline.desc()):
            pline = Db.Polyline.cast(curve)
```

## Garbage collection
Like ARX and .NET, database objects have close methods to close objects when your done with them. Like .NET, Python also has garbage collection but the behavior is different in that Python’s functions provide a scope similar to .NET’s using statement.

```py
# Objects will be closed for you at the end of foo
def foo(ids : list[Db.ObjectId]):
    for _id in ids:
        dbo = Db.DbObject(_id, Db.OpenMode.kForWrite)
```

The order of garbage collection is something to consider, Its First in, First out.  This can sometimes cause issues, an example would be reading in a side database. You have to take care that the side database is collected after its contents are collected, we can do this by introducing a scope. 

Best practice:
```py
# Scope, objects will be closed before read_database 
def do_something(sideDb: Db.Database):
    brt = Db.BlockTableRecord(sideDb.modelSpaceId())
    for _id in brt.objectIds():
        dbo = Db.DbObject(_id, Db.OpenMode.kForWrite)

# database is deleted last
def read_database():
    sideDb = Db.Database(False, True)
    sideDb.readDwgFile("PATH")
    sideDb.closeInput(True)
    do_something(sideDb)
```
