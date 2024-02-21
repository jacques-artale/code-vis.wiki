# ASTBuilder Module
The ASTBuilder module exports functions which can be used to parse JavaScript and build an [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) using [Esprima](https://esprima.org/index.html).
## buildAst()
This function can be called to create an Abstract Syntax Tree from given JavaScript code.
#### Parameters:
|Parameter|Description|
|-----|-----|
|`code`|A `string` representing code, such as `'var a = 10; console.log(a * 2);'`.|
|`useLoc`|A `boolean` value, a `true` value will give each node in the tree corresponding locations (row, column) in `code`. Value is `true` by default.|
#### Returns:
If the parsing was successful an AST will be returned:
```
{
    type: 'parsed',
    code: ast
}
```
In case `code` is not valid, an error will be returned:
```
{
    type: 'error',
    description: String,
    line: Number,
    column: Number
}
```
### Example Usage:
```
import { buildAst } from './modules/ASTBuilder.js';

const code = 'var a = 10; a++;'
const parsedCode = buildAst(code, false).code;
const jsonAST = JSON.stringify(parsedCode, null, 2);

console.log(jsonAST);
```
#### Output:
```
{
    "type": "Program",
    "body": [
        {
            "type": "VariableDeclaration",
            "declarations": [
                {
                    "type": "VariableDeclarator",
                    "id": {
                        "type": "Identifier",
                        "name": "a",
                        "nodeId": 3
                    },
                    "init": {
                        "type": "Literal",
                        "value": 10,
                        "raw": "10",
                        "nodeId": 4
                    },
                    "nodeId": 2
                }
            ],
            "kind": "var",
            "nodeId": 1
        },
        {
            "type": "ExpressionStatement",
            "expression": {
                "type": "UpdateExpression",
                "operator": "++",
                "argument": {
                    "type": "Identifier",
                    "name": "a",
                    "nodeId": 7
                },
                "prefix": false,
                "nodeId": 6
            },
            "nodeId": 5
        }
    ],
    "sourceType": "script",
    "nodeId": 0
}
```

## getNodeLocation()
This function can be used to find the corresponding location of a node in the original code for the AST.
>[!IMPORTANT]
> The AST provided must have been created with `useLoc = true`
#### Parameters:
|Parameter|Description|
|-----|-----|
|`root`|An AST to traverse.|
|`nodeId`|The id for the node we are searching for.|
#### Returns:
If the node was found in the tree an array with the location will be returned, such as:
```
[start.line, start.column, end.line, end.column]
```
If the node was not found in the tree an empty array will be returned.