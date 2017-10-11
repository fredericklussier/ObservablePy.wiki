Get a list of overvable elements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
get the list of properties that have observable decoration

.. code-block:: python

    from Battery import Battery

    self.battery = Battery()
    print(self.battery.getObservableElements())

.. code-block:: batch

    ["voltage", "level"]

Does the class has observable element(s)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Mention if class has observable element.

.. code-block:: python

    from Battery import Battery

    self.battery = Battery()
    print(self.battery.hasObservableElements())

result:

.. code-block:: batch

    True

Is this is an observable element
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Mention if an element is an observable element.

* Element (str): the element name to evaluate

.. code-block:: python

    from Battery import Battery

    self.battery = Battery()
    print(self.battery.isObservableElement("temperature"))

result:

.. code-block:: batch

    False

Does it has observer(s)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Mention if the instance of the class has observer.

.. code-block:: python

    from Battery import Battery

    self.battery = Battery()
    print(self.battery.hasObservers())

result:

.. code-block:: batch

    True

Get the observer(s)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Get the list of observers ot the instance of the class.

.. code-block:: python

    from Battery import Battery

    self.battery = Battery()
    print(self.battery.getObservers())

result:

.. code-block:: batch

    [{"voltage": ["changeStatehandle"]},{"level": []}]