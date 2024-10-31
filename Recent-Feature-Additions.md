
Additions to the package

* [Virtual file projects](https://github.com/fermitools/data_dispatcher/pull/1) You can say `ddisp project create -A "virtual=true"` and it should ignore file locations for that project and deliver files which have no locations. , you can pass attributes in the python api as well:
```
ddcl = DataDispatcherClient()
info =  ddcl.create_project( [], project_attributes = {"virtual": True}, query="files from ns:dataset") 
```