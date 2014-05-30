## Internal paths
Unlike most web applications, WebWidgets does not have separate files to provide URL navigation. Instead it has internal paths, that is any path after the deployment path is handled by the application to navigate to different views or states of the application.

Since 

## Access paths
A website can have multiple domain names(hostnames) and internal paths to access a certain state of the application. Google search is a very good example, the same search page has been localized in many different ways, according to languages and even countries. Google French(language): www.google.com/fr; Google France: www.google.fr; Google Pakistan: www.google.com.pk and so on.

Access path is path to the application uniquely identified by a combination of hostname and internal path. An access path tells WebWidgets what kind of content the user is asking. WebWidgets use access paths to distinguish between the following but are not limited to
* Pages
* Languages
* Countries
* Mobile UI version

There may be multiple access paths obtained from a single URL. Page, language and mobile UI access paths can be used together to access a page, set a specific language and set weather a mobile UI should be used.

## Reserved internal paths
Languages, countries, mobile UI switching are managed by WebWidgets itself, therefore it reserves these access path's and gives access to 2 functions. `internalPathAfterReserved(std::string after)` which returns the internal path with the reserved part excluded. `setInternalPathAfterReserved(std::string internalPath)` which sets the internal path after the reserved part.

## Language access paths
