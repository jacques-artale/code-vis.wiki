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
- `parsedCode` - An Abstract Sytnax Tree (AST) built with Esprima. (See ASTBuilder)
- `updateCallback` - A callback function which the interpreter will call with information about the execution. The interpreter will send one of the following arguments with the function:
  * `{ command: 'updateScopes', scopes: [] }` - 
  * `{ command: 'consoleLog', argument: String }`
  * `{ command: 'updateActiveNode', nodeId: Number, NodeType: String }`
  * `{ command: 'updatedVariable', scopeId: Number, name: String, properties: [] | null }`
  * `{ command: 'createVariable', scopeId: Number, name: String }`
  * `{ command: 'accessVariable', scopeId: Number, name: String, properties: [] | null  }` - Variable `name` in scope `scopeId` has been accessed
  * `{ command: 'error', error: String }` - Indicating that an error has occurred during execution with the error message in `error`
  * `{ command: 'end' }` - Indicating that all instructions has been executed

### interpretAllInstructions()
### interpretNextInstruction()
### clearInternalState()
### setParsedCode()

### General Interpret Functions
Each interpret function is equipped with state management to break down the expression/statement it represents into single instructions.

### Example Usage:
```
Interpreter interpreter = new Interpreter();
```