WebWidgets is a very flexible and powerful website CMS platform written in C++ with the help of Wt library. It is to feature the following
* Module based program with each module having it's own identity. However modules can be interconnected with each other.
* Each entity on the webpage as a widget which is kept in the server memory until it is removed from the webpage.
* [Modules](https://github.com/SaiFi0102/WebWidgets/wiki/Modules) required to manage every aspect of the website in a user-friendly way.
* Widgets to present/inquire data in different cases in different ways.
* Database storage system(ORM) with backend support(SQLite3, MySQL, PostgreSQL, Firebird)
* Extensibility‎ by allowing new modules and modification of built in modules from dynamically linked libraries.
* Control Panel to add/remove/modify the built in modules.

## Todo
* Handle errors by emitting a signal to allow admin widgets that log errors
* Use `Wt::Dbo::ptr<Dbo>` instead of `Dbo` in DboDatases because contents in a ptr are not meant to be changed. Even creating .css file is not necessary if ptr<Dbo> can be used since the memory is shared
* Get access path from internal path and host name in `AccessPathDatabase`
* Configuration of mobile browser redirect mode
* Mobile access path
* Instead of assuming the ID of a dbo use `ptr<C>::id()`in `DboInstaller`
* `Application::internalPathAfter()`
* Add all ISO languages to database and add another field to distinguish between if language is to be used
* Configuration and allowing removing or forcefully adding www
* AccessPaths used to fix conflicts between internal paths between all modules
* Fix `DboDatabase::FetchAll()` not reloading properly
* Keep a record of hostnames used to visit website
* `StylesDatabase::CreateCssStyleSheets()` on first `WApplication`
* Built in style