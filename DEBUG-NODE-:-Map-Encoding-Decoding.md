
### [Debug Node]: Unable to handle JSON encode/decoding for data types of Map and Set. 

**Location of debugger node** <br/>
“./packages/node_modules/@node-red/nodes/core/common/21-debug.js”

**When it receives a message, the encoding process is as follows:** <br/>
this.on(“input” , callback) -> passes object to sendDebug(msg) -> passes to RED.util.encodeObject(msg)

**Location of function RED.util.encodeObject** <br/>
“./packages/node_modules/@node-red/util/lib/util.js”

After checking if the type of the format of the message is an Object, we then check if the type of the value for each key,value pair. if the type of the value is of object convert it to an array. 

`if(typeof value === "object"){
    try{
         value = Array.from(value.values())
       }catch(e){
        return value
       }
    }`
