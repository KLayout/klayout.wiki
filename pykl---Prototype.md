
The prototype is found in the [pymod branch](https://github.com/klayoutmatthias/klayout/tree/pymod). This build is enabled to produce a Python module. 

## Building

The `pykl` module will be built together with KLayout. After KLayout installation, the `pykl` module resides inside the installation tree. To use it, either copy the `pykl` folder to your Python installation or set `PYTHONPATH` to the location of the `pykl` folder.

## Using the module

Use the new modules this way:

```
import pykl.tl as tl

timer = pykl.tl.Timer()
```

```
import pykl.db as db

# instantiate a KLayout object
box = db.DBox(0, 0, 100, 200)
```

Since `lay` has dependencies on Qt modules, you need to use the following call for this module:

```
import pykl.QtCore
import pykl.QtGui
# On Qt5 only:
import pykl.QtWidgets
import pykl.lay

...
```

To get an index of the classes present in the modules, use:

```
import pykl.tl as tl
import pykl.db as db
import pykl.QtCore
import pykl.QtGui
# On Qt5 only:
import pykl.QtWidgets
import pykl.lay

print "\n".join(pykl.tl.__all__)
print "\n".join(pykl.db.__all__)
print "\n".join(pykl.lay.__all__)
```

The Qt binding classes are available to. Essentially this provides an alternative to PyQt:

```
from pykl.QtCore import *
from pykl.QtGui import *
from pykl.QtWidgets import *
from pykl.lay import *

app = QApplication([ "my_app" ])

w = LayoutView()
w.load_layout("myfile.gds", False)
w.max_hier()
w.show()

app.exec_()
# ensures that w is destroyed before app.
# Otherwise Qt segfaults.
w = None
```

## Roadmap

The core classes (tl, db) are well supported currently. Some open topics are not addressed yet:

* Consolidation of the API (specifically assigning the right modules, separating the `lay` modules functionality into UI aspects and geometry algorithms).
* Introduction of enhanced interfaces for the user interface components (instantiation, configuration, etc.)
* Automated generation and on-demand extraction of the Qt API for rich Qt version support of the Qt binding API
* Documentation extraction of the Qt binding API




