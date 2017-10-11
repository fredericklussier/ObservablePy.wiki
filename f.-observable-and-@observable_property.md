Controlling observables and diffusion
-------------------------------------
You can add an observable element dynamically without using the properties as well as remove it. 
And you have the control of when to diffuse changes.

The way to observe them does not change.

Declaring an observable elements dynamically:

.. code-block:: python

    class Battery(Observable):
    def __init__(self):
        super().__init__()
        ...
        self.addObservableElement("startup")

    def __del__():
        self.removeObservableElement("startup")

    def startUp():
        ...
        self.diffuse("startup", false, true)