WebWidgets is a very flexible and powerful website CMS platform written in C++ with the help of Wt library. It is to feature the following
* Module based program with each module having it's own identity. However modules can be interconnected with each other.
* Each entity on the webpage as a widget which is kept in the server memory until it is removed from the webpage.
* [Modules](https://github.com/SaiFi0102/WebWidgets/wiki/Modules) required to manage every aspect of the website in a user-friendly way.
* Widgets to present/inquire data in different cases in different ways.
* Database storage system(ORM) with backend support(SQLite3, MySQL, PostgreSQL, Firebird)
* Extensibility‎ by allowing new modules and modification of built in modules from dynamically linked libraries.
* Control Panel to add/remove/modify the built in modules.

## Todo
* Use DboLocalizedStrings to create WLocale from code in LanguagesDatabase::GetLocaleFromCode()
* Configuration and allowing removing or forcefully adding www
* AccessPaths used to fix conflicts between internal paths between all modules
* Report bug when entering internal path manually, the setInternalPath does not affect browsers internalPath
* StylesDatabase::CreateCssStyleSheets() on first WApplication
* Report bug with Wt::Dbo::ptr<const C>
* Fix order of FirstAccessPath lookup
* Fix DboDatabase::FetchAll not reloading properly
* Keep a record of hostnames used to visit website
* Built in style