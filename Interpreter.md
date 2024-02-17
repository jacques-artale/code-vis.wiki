# Interpreter Class
The interpreter is the heart of the application and allows for execution of JavaScript code with state management.
## Constructor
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
|`parsedCode`|An Abstract Syntax Tree (AST) built with Esprima. (See ASTBuilder)|
|`updateCallback`|A callback function which the interpreter will call with information about the execution|

#### Callback Command Details
The `updateCallback` function can be called by the interpreter with one of the following arguments:
  * updateScopes
    * `scopes: []` - The updated scopes array, indicating that the scopes have been updated.
  * consoleLog
    * `argument: String` - The argument that should be printed to the console.
  * updateActiveNode
    * `nodeId: Number, nodeType: String` - Indicates the current executing instruction has changed in the AST.
  * updatedVariable
    * `scopeId: Number, name: String, properties: null` - Indicates the value of the variable `name` in scope `scopeId` has changed.
    * `scopeId: Number, name: String, properties: []` - Indicates the property of the variable `name` in the path `properties` such as `name[properties[0]][properties[1]][...][properties[n-1]]` has changed.
  * createVariable
    * `scopeId: Number, name: String` - Indicates variable `name` in scope `scopeId` has just been declared.
  * accessVariable
    * `scopeId: Number, name: String, properties: null` - Indicates variable `name` in scope `scopeId` has been accessed.
    * `scopeId: Number, name: String, properties: []` - Indicates the property of the variable `name` in the path `properties` such as `name[properties[0]][properties[1]][...][properties[n-1]]` has been accessed.
  * error
    * `error: String` - Indicates an error has occurred with the error message in error.
  * end
    * Indicates all instructions have been executed.

Example from the interpreter class using the callback function:
```
this.updateCallback({ command: 'updatedVariable', scopeId: currentEnvironment.id, name: name, properties: properties });
```

## Main Methods
### interpretAllInstructions()
Calling this function will iterate over all nodes in the AST and execute the instructions.
### interpretNextInstruction()
This function will take the next node in the AST and execute the first instruction for that node. It will then increment the instruction pointer to the next instruction (if there are any) before returning.
### clearInternalState()
Calling this function will reset the interpreter to its initial state after calling the constructor. 
### setParsedCode()
#### Parameters:
|Parameter|Description|
|-----|-----|
|`parsedCode`|An Abstract Syntax Tree (AST) built with Esprima. (See ASTBuilder)|

Calling this function will reset the interpreter to its initial state after calling the constructor as well as replacing the AST in the interpreter with `parsedCode`.

## General Interpret Methods
Each interpret function is equipped with state management to break down the expression/statement it represents into single instructions.
For example, a `for statement` has 4 different parts and each one may include several instructions by themselves:
```
for (initialization; test; update) {
    block
}
```
When we encounter the `for statement` we will need to interpret these different phases in order. `initialization` &rarr; `test` &rarr; `block` &rarr; `update` &rarr; `test` etc.

Say we want to execute the instructions of these phases one at a time. This means that we will pause the current interpretation of the statement, interpret our desired phase, and later call the interpret function again to return to the `for statement` with the next phase. This state management will look something like this:
```
interpretForStatement(node) {
    if (for statement environment does not exist) {
        create new environment
        set phase to 'initialize'
    }

    switch (environment phase) {
        case 'initialize':
            set phase to 'test'
            interpret initialization phase
            break
        case 'test':
            set phase to 'body'
            interpret test phase
            break
        case 'body':
            if test was true
                set phase to 'update'
                interpret body
            if test was false
                remove for statement environment
            break
        case 'update':
            set phase to 'test'
            interpret update phase
            break
    }
}
```

### Return

## Environments


## The Environment Stack
As many of the statements and expressions in the AST can be nested, the interpreter works recursively to execute them. With the state management described above we create a new `environment` for each statement/expression. When we then encounter new statements/expressions within statements/expressions (such as a nested `for loop`) we interpret them recursively which may create more environments. The nature of recursive calls will allow information to be stored within each call but in our case, we want to choose ourselves when to interpret the next instruction and when to wait. Rather than implementing intervals and wait timers we keep track of the `environment stack`.

When we want a new environment, we create it, and push it onto the `environment stack`. When we want to execute the next instruction, we take the top environment from the stack and interpret the node for it. When we are done executing all instructions in the node, we pop the environment from the stack.

### createEnvironment()
#### Parameters:
|Parameter|Description|
|-----|-----|
|`parent`|The parent environment for our new environment, establishing a scope hierarchy.|
|`node`|The node in the AST that this environment represents, linking the environment to the AST.|
|`instructions`|An optional array of instructions to execute within the environment, specific to certain nodes.|
#### Returns:
```
{
    "id":                "A unique identifier for the environment",
    "variables":         "An array representing variables in the current scope",
    "arrayVariables":    "An array representing array variables in the current scope",
    "objectVariables":   "An array representing object variables in the current scope",
    "parentEnvironment": "Reference to the parent environment",
    "returnValues":      "A stack of return values from functions or blocks within the environment",
    "executionState": {
        "type":               "The type of the current instruction (for, while, if, etc.)",
        "phase":              "The phase of the current instruction (init, test, body, update, etc.)",
        "node":               "Reference to the node containing the instructions to execute",
        "instructions":       "The actual instructions to be executed",
        "instructionPointer": "The current position within the instructions array"
    }
}
```

## Example Usage:
```
Interpreter interpreter = new Interpreter();
```