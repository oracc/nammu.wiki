This is a bit of a hack but 


```
from nammu.controller.NammuController import NammuController
a = NammuController()
```

You can now interact with Nammu via the a object. 

For instance the JTextPane is hold in `a.atfAreaController.view.editArea`

For instance you can now do `a.atfAreaController.view.editArea.text = 'Here you can insert your text to replace the existing text'`