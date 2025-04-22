PyRx is very similar actually, thought the intent is to be able to write, load and run quick scripts without the need to compile. The syntax is more like ObjectARX, but includes styles from both. PyRx attempts to simplify using database objects with garbage collection.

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