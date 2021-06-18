 DESCRIPTION: 

**When loading the the module for a TypeDB client** the command to install the module is `npm install typedb-client`

**The require statement to load the module is:** `require("typedb-client/TypeDB")`


DEBUG:

**When debugging the flow to load an npm module inside of externalModule.js:**

Path to file : "packages/node_modules/@node-red/registry/externalModules.js"

1. inside of the function requireModule(module) , it fails while checking to see if the module exists externally 
2. it fails inside the third statement: (!knownExternalModules[module]) 
- in my case this checked for "typedb-client/TypeDB" which fails because it is initially registered as "typedb-client

3. get rid of the subpath: "typedb-client/TypeDB" --> "typedb-client" and make this the module path as well. this failed however because the type db client has to be loaded from the subpath ("typedb-client/TypeDB")

SOLUTION:

1. check in knownExternalModules for the main path but use the subpath in the externalModuleDir to load the right module. 

`

    var module_subpath = module

    if(module.includes("/")){ 
        var slash_index = module_subpath.indexOf("/")
        module = module_subpath.slice(0, slash_index)
    }
    
    ...

    // further down in that section of the code
    const moduleDir = path.join(externalModuleDir,"node_modules",module_subpath);
`