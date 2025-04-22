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

