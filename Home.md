WebWidgets is a very flexible and powerful website CMS platform written in C++ with the help of Wt library. It is to feature the following
* Module based program with each module having it's own identity. However modules can be interconnected with each other.
* Each entity on the webpage as a widget which is kept in the server memory until it is removed from the webpage.
* [Modules](https://github.com/SaiFi0102/WebWidgets/wiki/Modules) required to manage every aspect of the website in a user-friendly way.
* Widgets library to create pages in a drag and drop environment.
* Database storage system(ORM) with backend support(SQLite3, MySQL, PostgreSQL, Firebird)
* Extensibility‎ by allowing new modules and extension of built in modules from dynamically linked libraries.
* A dynamic environment with user/administrator updates in real time.
* Control Panel to add/remove/manage the modules and almost every aspect of the website.

## Todo(Priority)
1. Page stack/template managing widget
2. Parent/Child pages
3. Default style

## Todo
1. Wt Dbo Ptr reference counting is not thread safe
2. Use `WServer::postAll()` instead
2. Configuration of mobile browser redirect mode
3. Configuration and allowing, removing or forcefully adding www
5. Consider abstracting DboDatabase
6. Server signal utility