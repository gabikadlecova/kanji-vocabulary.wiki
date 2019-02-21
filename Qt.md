The GUI of the application has been developed using Qt 5.12.0 library.

## Qt Widgets
There are two main modules for GUI development in Qt. The original module is Qt Widgets, which provides a C++ interface, while the newer one is called Qt Quick. The latter uses a markup language QML, which is a declarative language (similar to CSS and JSON) for designing GUIs. It is used alongside Javascript.

I used Qt Widgets in my projects, as the application was a semestral project for a C++ class and the amount of C++ code in a Qt Quick application would be too small.

## Signals and slots
[Signals and slots](https://doc.qt.io/qt-5/signalsandslots.html) mechanism is a technique of communication between objects. Signals are used to notify other objects if a change occurs, whereas slots are used as handlers of signals.

To take advantage of this mechanism, an class must inherit from QObject or from some of its subclasses. Then, a set of signals and public/private slots can be declared. Other QObjects can then connect the signals to their own slots to handle a particular event. An example would be the ```QPushButton::clicked``` signal, which can be connected to a custom handler.

More concretely, a slot is a normal member function with the ability of being able to connect to signals. It can be public or private and even be declared as virtual. Sometimes it is convenient to use a lambda function instead of a simple member method. A signal is used as ```emit signal(args);```, which fires the signal and executes connected slots one by one.

To connect a signal and a slot, both of them must have exactly the same signature. A signal can have multiple handlers and a slot can be triggered by multiple signals.

## Design
The design can be either created graphically using Qt Designer, or declaratively with C++ code. I used the second method as it enables to put all design changes in one place close to the connects and business logic. It also provides some advanced methods which are not available in the designer.

## Memory management
The Qt library uses a specific method of memory management. The Qt objects are in a parent-child relationship, where the parent is responsible for the deletion of all child objects. Such relationship is usually set in the constructor or via methods like ```addWidget(QWidget *)``` (usually members of a layout widget and of some wrapper-like widgets).

As this is approach is an example of a memory management 'before C++11', I tried to use it only when working directly with QObjects and to prefer move semantics if possible.