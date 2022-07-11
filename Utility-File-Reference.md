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


1) decInterp.decInterp[fixedLine, varGetCallback, sendError]: See Utility File Reference
**RETURNS:**
editLine: This is a list of all arguments in the line separated by commas EX: "(1, 2, 3)" -> [1, 2, 3]
dataTypes: List of all data types found in line
valid: bool of whether there were any invalid things done on the line *You don't need to handle these errors, as the decInterp will already do them