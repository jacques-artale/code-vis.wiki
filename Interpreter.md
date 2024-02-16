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

### Parameters:
- `parsedCode` - An ast build with Esprima
- `updateCallback`

### Example Usage:
```
Interpreter interpreter = new Interpreter();
```