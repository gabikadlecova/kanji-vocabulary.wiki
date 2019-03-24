![Architecture](./images/arch.png)

This diagram shows logical dependencies between the Widgets. Although some pages are shown to be accessible through button clicked signals, only the MainPage changes the current page.

The CRUD operations and filtering are performed solely by sending requests from the MainPage to a kanji library (or in case of save and load to LibManip). If a different page needs to perform such operation, it must signalize the request to MainWidget.

MainWidget also contains all business logic, it takes care of connecting signals and slots of the other Widgets and initializes them properly.

## Page change
Pages are placed in a page stack. This is done either by adding them to KanjiWidget (the home page) or manually (```pageStack.addWidget()```). Whenever a page should be opened, the preceding page must emit a signal which will be handled in MainWidget. There, page stack id is modified and the page is shown. MainWidget also handles "go back" and "home" features.

## Menu
The MainWidget contains two parts - the page stack and a menu. The menu is therefore shown for all widgets displayed on top of the stack, unless explicitly hidden. It can be temporarily replaced with a custom menu if a page signalizes so.

# Other pages
The other pages present an elaborate layout with some more specific QWidgets. These are connected to the private slots of its parent page Widget. The main purpose of the pages is to display content, interact with the user and forward requests to the MainWidget.

## Home page
The home page provides buttons which link to other pages as well as buttons which can trigger custom methods. The first kind is achieved through ```addWidget``` method, which also adds the page to the page stack. The second kind is achieved through adding the initialized button through ```addButton``` method.

## Kanji list
KanjiListWidget contains a QListView with a custom model. KanjiListModel inherits from QAbstractListModel and serves as a wrapper around a vector of kanji compounds. By selecting items of the QListView, kanji compounds can be directly accessed. By selecting an item, a DetailPage is signalized to be opened and its contents are updated via a signal with the selected compound data.

## Filtering
The filter dialog is invoked from the KanjiListWidget. It collects user input and forwards it to the MainWidget via signals. The result data is then included in a signal emitted from MainWidget and can be handled by KanjiListWidget (to update its contents).

## Detail, edit, add
These pages are made of QLabels and/or QLineEdits. Values of these Widgets are updated through signals emitted from the KanjiListWidget. If the user submits any data, the change is reflected by emitting a signal which is handled in MainWidget.

## Training
During a training session, kanji compound level and timestamp is updated according to user responses. The data is not submitted until the user chooses to exit the training and to save or until they will have repeated all compounds.

If the user submits a positive answer, the level doubles, otherwise it is set to 1. It is always in the interval [1; max_level]. By changing level, the timestamp is updated to ```std::chrono::system_clock::now()```.

## Settings
Settings can be changed in the SettingsDialog. If the user saves the settings, it is saved to a default config file or to a user specified path. If the user saves the settings to a custom location, they can load it later to the app.