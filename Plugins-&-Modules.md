Adonis expects any modules it's loading to return a function containing the module's code to run. Adonis will require the module, set the returned function's environment to a custom one containing all important variables, and will execute the function.

Plugins are loaded without yielding and will be loaded only after all of the core modules are loaded. 

## User defined modules (plugins)
Developers can create custom modules for Adonis to load without needing to alter Adonis's MainModule. 
Simply add modules to Adonis_Loader > Config > Plugins

Server modules should have names starting with "Server: " 
Client modules should have names starting with "Client: "
Example: "Server: CustomChatHandler"

The module's name will be used by Adonis to determine if the module is a client plugin or a server plugin. The modules will be loaded after the "Core" modules finish loading.  

Plugins have the same level of access as any of Adonis's "Core" modules. Because of this, plugin modules are free to add, remove, and change whatever they like. It is advised, however, that you avoid removing any tables, functions, or objects and instead replace them with "dummy" alternatives to avoid causing serious errors.