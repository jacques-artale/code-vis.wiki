# Interpreter Class
The interpreter is the heart of the application and allows for execution of JavaScript code with state management.
### Constructor
The constructor looks as follows:

```
constructor(parsedCode, updateCallback) {
  this.parsedCode = parsedCode;
  this.updateCallback = updateCallback;

  this.globalEnvironment = this.createEnvironment(null, parsedCode, parsedCode.body);
  this.globalEnvironment.executionState.type = 'global';
  this.environmentStack.push(this.globalEnvironment);
}
```
#### Parameters:
|Parameter|Description|
|-----|-----|
|`parsedCode`|An Abstract Sytnax Tree (AST) built with Esprima. (See ASTBuilder)|
|`updateCallback`|A callback function which the interpreter will call with information about the execution|

#### Callback Command Details
The `updateCallback` function can be called by the interpreter with one of the following arguments:
  * updateScopes
    * `scopes: []` - The updated scopes array indicating that the scopes have updated.
  * consoleLog
    * `argument: String` - The argument that should be printed to the console.
  * updateActiveNode
    * `nodeId: Number, nodeType: String` - Indicates the current executing instruction has changed in the AST.
  * updatedVariable
    * `scopeId: Number, name: String, properties: [] | null` - Indicates the value of the variable name in scope scopeId has changed.
  * createVariable
    * `scopeId: Number, name: String` - Indicates a variable name in scope scopeId has just been declared.
  * accessVariable
    * `scopeId: Number, name: String, properties: [] | null` - Indicates a variable name in scope scopeId has been accessed.
  * error
    * `error: String` - Indicates an error has occurred with the error message in error.
  * end
    * Indicates all instructions have been executed.

Example from the interpreter class using the callback function:
```
this.updateCallback({ command: 'updatedVariable', scopeId: currentEnvironment.id, name: name, properties: properties });
```

### interpretAllInstructions()
Calling this function will iterate over all nodes in the AST and execute the instructions.
### interpretNextInstruction()
Calling this function will take the next node in the AST and execute the first instruction for that node.
### clearInternalState()
Calling this function will reset the interpreter to its initial state after calling the constructor. 
### setParsedCode()
|Parameter|Description|
|-----|-----|
|`parsedCode`|An Abstract Sytnax Tree (AST) built with Esprima. (See ASTBuilder)|

Calling this function will reset the interpreter to its initial state after calling the constructor as well as replacing the AST in the interpreter with `parsedCode`.

### General Interpret Functions
Each interpret function is equipped with state management to break down the expression/statement it represents into single instructions.

### Example Usage:
```
Interpreter interpreter = new Interpreter();
```