# Python development

## Get version
```
import pyevt

pyevt.get_version()
```

## Open file
```
import pyevt

evt_file = pyevt.file()

evt_file.open("AppEvent.evt")

evt_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyevt

file_object = open("AppEvent.evt", "rb")

evt_file = pyevt.file()

evt_file.open_file_object(file_object)

evt_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyevt

help(pyevt)
help(pyevt.file)
```

