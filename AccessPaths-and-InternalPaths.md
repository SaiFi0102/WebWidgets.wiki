## Internal paths
Unlike most web applications, WebWidgets does not have separate files to provide URL navigation. Instead it has internal paths, that is any path after the deployment path is handled by the application to navigate to different views or states of the application.

## Access paths
Access path is the path to a part of an application uniquely identified by a combination of hostname and internal path. An access path tells WebWidgets what kind of content the user is asking. WebWidgets use access paths to distinguish between the following but are not limited to
* Pages
* Languages
* Countries
* Mobile UI version
* API or automated notification requests(such as PayPal IPN)

A website can have multiple domain names(hostnames) and internal paths to access a certain part(such as a page) of an application. Google search is a very good example, the same search page has been localized in many different ways, according to languages and even countries. Google French(language): www.google.com/fr; Google France: www.google.fr; Google Pakistan: www.google.com.pk and so on.

There may be multiple access paths obtained from a single URL. Page, language and mobile UI access paths can be used together to access a page, set a specific language and set weather a mobile UI should be used.

Since most websites can be accessed with or without the "www." sub domain, access paths hostnames that do not contain a sub domain will checked with and without "www." sub domain.

## Conflicting access paths
Access paths may conflict with each other where there are two access paths such that
* One that is **based on hostname** and independent of internal path
* One that is **based on internal path** and independent of hostname

And if the website is accessed with such a hostname and internal path, WebWidgets will choose the one the administrator has set in the configuration. There are configurations for both language access path conflicts and country access path conflicts.

The following access paths may conflict, however, WebWidgets prioritizes them in the following order

1. One that is **based on the combination of both, hostname and internal path**
2. One that is **based on hostname** OR one that is **based on internal path**. Only one is considered according to the configurations as explained in the previous paragraph

## Reserved internal paths
WebWidgets reserves the following access paths's internal paths in the following order

1. Mobile UI mode access path
2. Country access path -OR- Language access path

WebWidgets also provide three functions to deal with reserved internal paths
* `internalPathAfterReserved(std::string after)` which returns the internal path with the reserved part excluded.
* `setInternalPathAfterReserved(std::string internalPath)` which sets the internal path after the reserved part.
* `const WSignal<void> &internalPathAfterReservedChanged()` which is emitted only when `setInternalPathAfterReserved()` is used to change internal path.

## Language access paths
Languages access paths can be
* A specific hostname(example: `[www.]website.fr/...`, `[www.]website.cn/...`)
* A specific internal path independent of hostname(example: `[www.]website.co.uk/en`, `[www.]webite.us/en`, `[www.]website.com/en`, `.../en`)
* A combination of hostname and internal path(example: `[www.]website.pk/ur`)

Language change due to change in internal path will only occur when the new internal path and the hostname is associated to a language access path. If the user changes hostname, a new session would be created with the language associated with that hostname and internal path.

## Language access path in internal paths
WebWidgets allows several modes of how to show language access path in internal paths.
### 1. Always show language
Language internal path will always be shown if the access path has an internal path. Even if internal path path is entered without language, WebWidgets will add it again.
### 2. Always show language but hide default language
If the language selected by the user is the default language, it will be removed from internal path, even if intentionally added, WebWidgets will remove it again. Other languages will always be shown as in option 1.
### 3. No restrictions but hide default language
WebWidgets will not add or remove language from internal path except if the language selected is the default language.
### 4. No restrictions
WebWidgets will not add or remove any language from internal path.
### 5. Language is NOT considered from internal path
This may or may not be implemented or removed.

## Country access paths
Country access paths are not implemented yet.