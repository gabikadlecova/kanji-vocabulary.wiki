The GUI of the application has been developed using Qt 5.12.0 library.

## Qt Widgets
There are two main modules for GUI development in Qt. The original module is Qt Widgets, which provides a C++ interface, while the newer one is called Qt Quick. The latter uses a markup language QML, which is a declarative language (similar to CSS and JSON) for designing GUIs. It is used alongside Javascript.

I used Qt Widgets in my projects, as the application was a semestral project for a C++ class and the amount of C++ code in a Qt Quick application would be too small.

## Signals and slots
[Signals and slots](https://doc.qt.io/qt-5/signalsandslots.html) mechanism is a technique of communication between objects. Signals are used to notify other objects if a change occurs, whereas slots are used as handlers of signals.

To take advantage of this mechanism, an class must inherit from QObject or from some of its subclasses. Then, a set of signals and public/private slots can be declared. Other QObjects can then connect the signals to their own slots to handle a particular event. An example would be the ```QPushButton::clicked```

## Design

## Memory management