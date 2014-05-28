Mapped DboDatabase is a class that maps `Wt::Dbo::ptr<...>` objects in memory when the server is initialized. It may be accessed by multiple sessions and threads. The purpose of such a database is so that session independent data can be shared between sessions without having to duplicate the data. DboDatabase's getter functions are also much faster than looking up in the database backend on demand since the data is mapped in memory instead of disk.

### Necessary characteristics for a DboDatabase
A Mapped DboDatabase must have the following characteristics
* A mutex with read/write locking functions
* 1 or more containers to map `Wt::Dbo::ptr<...>` objects
* A `FetchAll()` function that loads/reloads data from the backend. This function must write lock the mutex before any making any changes to object members and must have a strong exception safety to make sure that any changes are reverted in the case of an exception being thrown.
* All `Wt::Dbo::ptr<...>` must be disconnected from `Dbo::Session` management before reloading data.
* `Wt::Dbo::ptr<...>` objects must never be modified from within DboDatabase nor from outside of DboDatabase.
* `Wt::Dbo::ptr<...>` getter functions must return const protected Dbo. `Wt::Dbo::ptr<const Dbo>`

### Significance of disconnecting `Wt::Dbo::ptr<...>` before reloading
`Wt::Dbo::Session` itself maps all loaded `Wt::Dbo::ptr<...>` objects. Attempting to reloading data from database using `Wt::Dbo::collection` would simply return the same `Wt::Dbo::ptr<...>` to prevent unnecessary look up in the database backend. Since the `Wt::Dbo::ptr<...>` objects can be shared between multiple sessions, simply re fetching the data in `Wt::Dbo::ptr<...>` objects would result in change of data without the knowledge of the sessions which can cause unexpected behavior.

To prevent this, `Dbo::Session::disconnectAll()` removes all mapped `Wt::Dbo::ptr<...>` objects from `Dbo::Session` management. Reloading `Wt::Dbo::ptr<...>` objects using `Wt::Dbo::collection` would no longer return the preloaded `Wt::Dbo::ptr<...>` instead it will fetch from the backend. The old `Wt::Dbo::ptr<...>` objects would be dereferenced from DboDatabase and as the nature of smart pointers, the ones that are still in reference in a session would not get deleted.