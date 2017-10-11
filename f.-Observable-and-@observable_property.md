@observable_property
--------------------
A simple way to create an observable element is to use the decoration.

.. code-block:: python

    from observablePy import Observable, observable_property

    class Battery(Observable):
    def __init__(self):
        super().__init__()
        self.__voltage = 0
        self.__level = 0.0

        self.addObservableElement("startup")

    @observable_property
    def voltage(self):
        return self.__voltage

    @voltage.setter
    def voltage(self, value):
        self.__voltage = value

Controlling observables and diffusion
-------------------------------------
You can add an observable element dynamically without using the properties as well as remove it. 
And you have the control of when to diffuse changes.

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