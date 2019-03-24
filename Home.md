Kanji vocabulary is a personal dictionary of Japanese words written in C++ using Qt. The application enables users to maintain their own dictionary of kanji compounds. It also provides a flashcard-based training system, which takes advantage of the [spacing effect](https://fs.blog/2018/12/spacing-effect/).

## Motivation
Kanji vocabulary was inspired by the Android app 'Kanji renshuu', which is unfortunately not officially available anymore. The application introduced the flashcard spacing training, which proved very effective for me. However, it supported only single kanji characters and as I progressed in my studies, it became insufficient. Therefore, Kanji vocabulary has been developed as to support kanji compounds.

Unlike the original app, which had a database of possible kanji characters, Kanji vocabulary works as a personal dictionary. As it works with compounds, the database would have to be very large, with the risk of some particular words missing. This simplistic format should be ideal for beginners and for those who learn Japanese as a hobby.

## Users
In this section the usage of the application is described.

* [Basics](./Basics) - short description of the app
* [Settings](./Settings) - change app settings
* [Library](./Library) - work with the list of compounds
* [Filtering](./Filtering) - filter the list
* [Training](./Training) - remember the compounds

## Developers
Details of the implementation are described here. The application has been developed in C++ using Qt 5.12.0 and compiled with the MSVC2017 compiler.

* [Qt](./Qt) - important features used in this app
* [Writing and reading data](./Writing-and-reading-data) - saving and loading the app state
* [Architecture](./Architecture) - dependencies between Widgets
* [Configuration](./Configuration) - changing app parameters

## Installation
Kanji vocabulary is available for Windows 64-bit.