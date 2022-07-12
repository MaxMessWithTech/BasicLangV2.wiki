<img src="https://github.com/MaxMessWithTech/BasicLangV2/blob/main/frontend/src/componets/BasicLangLogo.svg" width="60%" />

# blcolors
**Description** - This allows the use of colors in logs (both print and log-callback)
## Classes
### Blcolors Vars
BLACK, RED, GREEN, YELLOW, BLUE, MAGENTA, CYAN, WHITE, BOLD, UNDERLINE, REVERSED, CLEAR
## Example
`print(f"{blcolors.blcolors.RED}TEST{blcolors.blcolors.CLEAR}")`

# customListToStr(not for use in custom modules)
**Description** - Converts for the Declaration Interpreter, as it needs a for loop to be converted into something that looks like multiple args to the Declaration Interpreter

# Decloration Interpreter
**Description** - Takes a string line, splits it by args in the line, then finds all vars and other data types, and converts them to their python data types and classes. It then returns a list with all the arguments, with each argument a concatenated value. In addition, it also returns a list of used data types, and if the line was valid. The decInterp.py file only manages the high level of arguments, then passes it on to the partInterp.py file for the low-level conversion. 
## Arguments
### Required
1) line[str]: This is all the data between the parenthesis of your function, including all special chars and quotation marks. Ex: print("Hello World") -> "Hello World"
2) getVars[func]: This is a reference to the parent object's getVars argument that it sent by default to all package classes. See [Custom Library Creation](https://github.com/MaxMessWithTech/BasicLangV2/wiki/Custom-Library-Creation)
3) errorCallback[func]: This is a reference to the parent object sendError function that is expected to be defined. See [Custom Library Creation](https://github.com/MaxMessWithTech/BasicLangV2/wiki/Custom-Library-Creation)
### Optional
1) returnOutputStr[bool]: If true, it will return all strings without quotation marks (default is True)
2) createVarCallback[func]: If provided, the decInterpreter will create any vars that don't exist. This should just be the varAddCallback function that gets passed to the run function of the object. (default is None)
3) parent[NOT FOR MOTIFICATION]: DONT CHANGE! This handles recursive handling while processing nested arrays
4) splitByFirst[list(str)]: This allows you to split by custom operators specific to the module that is calling it. Ex: splitByFirst=["in"]
## Returns
1) editLine: This is a list of all arguments in the line separated by commas EX: "(1, 2, 3)" -> [1, 2, 3]
2) dataTypes: List of all data types found in line
3) valid: bool of whether there were any invalid things done on the line *You don't need to handle these errors, as the decInterp will already do them
## Example
`decInterp.decInterp["\"Hello World\"", varGetCallback[func], sendError[func]]` 
See [Custom Library Creation](https://github.com/MaxMessWithTech/BasicLangV2/wiki/Custom-Library-Creation)

# Interpret Object 
[Should never be necessary]

**Description** - Creates an object based on the declaration. Essentially, it finds the object associated with the string declaration, then it creates that object and passes it back. 
## Arguments
1) line
2) errorCallback
3) headless=False
4) sendCommandCallback=None
## Returns
1) obj: The object that the line called for


