Mapped DboDatabase is a class that maps `Wt::Dbo::ptr<...>` objects in memory when the server is initialized. It may be accessed by multiple sessions and threads. The purpose of such a database is so that session independent data can be shared between sessions without having to duplicate the data. DboDatabase's getter functions are also much faster than looking up in the database backend on demand since the data is mapped in memory instead of disk.

## Characteristics for a DboDatabase
A Mapped DboDatabase must have the following characteristics
* A mutex with read/write locking functions
* 1 or more containers to map `Wt::Dbo::ptr<...>` objects
* A `FetchAll()` function that loads/reloads data from the backend. This function must write lock the mutex before any making any changes to object members and must have a strong exception safety to make sure that any changes are reverted in the case of an exception being thrown.
* All `Wt::Dbo::ptr<...>` must be disconnected from `Dbo::Session` management before reloading data.
* `Wt::Dbo::ptr<...>` objects must never be modified from within DboDatabase nor from outside of DboDatabase.
* `Wt::Dbo::ptr<...>` getter functions must return const protected Dbo. `Wt::Dbo::ptr<const Dbo>`
* A read lock that can be grabbed from outside DboDatabase

## Significance of disconnecting pointers before reloading
`Wt::Dbo::Session` itself maps all loaded `Wt::Dbo::ptr<...>` objects. Attempting to reloading data from database using `Wt::Dbo::collection` would simply return the same `Wt::Dbo::ptr<...>` to prevent unnecessary look up in the database backend. Since the `Wt::Dbo::ptr<...>` objects can be shared between multiple sessions, simply re fetching the data in `Wt::Dbo::ptr<...>` objects would result in change of data without the knowledge of the sessions which can cause unexpected behavior.

To prevent this, `Dbo::Session::disconnectAll()` removes all mapped `Wt::Dbo::ptr<...>` objects from `Dbo::Session` management. Reloading `Wt::Dbo::ptr<...>` objects using `Wt::Dbo::collection` would no longer return the preloaded `Wt::Dbo::ptr<...>` instead it will fetch from the backend. The old `Wt::Dbo::ptr<...>` objects would be dereferenced from DboDatabase and as the nature of smart pointers, the ones that are still in reference in a session would not get deleted.

## Strong exception safety
A common practice to create strong exception safety is the following
`void DboDatabase::FetchAll()`
`{`
  `WRITE_LOCK;`
  `PtrMapType tempMap; //Create a temporary object of the same type and swap data. We'll swap it back if any exception is caught`
  `tempMap.swap(PtrMap) //PtrMap is a member of DboDatabase`
  `try`
  `{`
    `//Fetch from database backend here`
  `}`
  `catch(...)`
  `{`
    `PtrMap.swap(tempMap);`
  `}`
`}`

## Handling reload safely
Data maybe reloaded at anytime, although a mutex would provide the thread concurrency safety, however, the Application data synchronization may be affected if `FetchAll()` is called during a procedure such as initialization of an Application. For example if a default language configuration is used in a condition, suddenly after that `FetchAll()` is called from another thread. Another problem may occur if that language got deleted during that `FetchAll()`, the application would not find the default language in the database and all strings would printed as ??key??. Such a problem will be referred to as (DboDatabase) data synchronization problem.

Some DboDatabase may be able to solve this problem more easily than others. Some may not even require any further synchronization and some may require restarting all sessions. It depends on how the DboDatabase is being used.

### Common options to solve data synchronization problem
**Read locking the DboDatabase**

This will hold up the `FetchAll()` call until the a procedure that grabbed the lock finishes. For some cases this may be a complete solution however this should be used together with another solution if the synchronization problem may occur in at any time in a session.

**Cached DboDatabase**

If the changes are not expected to be considered immediately, read [Cached DboDatabase](#cached-dbodatabase) heading

**Post changes**

If the changes do not affect the program's logic and only affects the user interface, it can simply be posted to all the sessions to update the data.

**Restart applications**

This is a catch all solution. Applications should be restarted after all events are handled(TODO check for a safe way to restart application).

**Disable reloading**

If there are no effective solution or reloading is simply not required, reloading may be disabled.

## How WebWidgets handle reloading

### ModulesDatabase
Reloading is disabled for modules database due to the facts
* If any new module is added or delete it would require a server restart to load the module library
* Module names/versions are not included in any part of the application except for control panel

### ConfigurationsDatabase
All sessions cache configurations, therefore a reload would only affect future sessions. Control panel would also have a restart applications option in case the change of configuration is very important.

### StylesDatabase
Posts the following changes to all sessions
* Style CssStyleSheet(cleared and repopulated)
* Template CssStyleSheets(cleared and repopulated)
* Dbo Templates(new `Dbo::ptr<...>` replaces the old one)

If the selected style is deleted, non-cached version of ConfigurationsDatabase is used to check the default style and that style is set as the current style.

### LanguagesDatabase
Posts the changes to all widgets that uses `tr()` or `trn()` in all sessions by replacing the old `Dbo::ptr<...>` with the new one.

If the selected language is deleted or uninstalled, non-cached version of ConfigurationsDatabase is used to check the default language access path. If the access path does not require change in hostname, the language is simply changed otherwise the language is not changed and the cached version of the deleted language is used. Future calls to `tr()` or `trn()` would translate to default language. A notification is given to the user to switch to the default language.

### PagesDatabase
Posts the changes to all sessions. If a page loaded in a session is deleted, it is removed from . If the user is currently on that page, forms are disabled and the user is notified of the deletion.

### AccessPathsDatabase
To be determined.

## Cached DboDatabase
If the changes in DboDatabase are not expected to be considered by a session immediately, a `DboDatabaseCache` class can be used to store all `Wt::Dbo::ptr<...>` for the session, this `DboDatabaseCache` would not react to changes and will retain the old `Wt::Dbo::ptr<...>` objects till the end of the session. Old sessions would keep the old data and new session will use the new data.

It is important to grab a read lock in the database by creating a RAII `ReadLock` class before copying the `Wt::Dbo::ptr<...>` objects from the active database.

**(NOT CONFIRMED)** If your database has too many items, consider using `Boost.MultiIndex` as it does not create a copy of the key objects unlike stl containers such as std::map