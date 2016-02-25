This is a bit of a hack but if you start `jython` from  nammu/python and run. (Ensuring that pyoracc, ply and mako are installed) you can interact with nammu from the console. Currently at least the images for buttons are not loaded correctly


```
from nammu.controller.NammuController import NammuController
a = NammuController()
```

You can now interact with Nammu via the a object. 

For instance the JTextPane is hold in `a.atfAreaController.view.editArea`

For instance you can now do `a.atfAreaController.view.editArea.text = 'Here you can insert your text to replace the existing text'`