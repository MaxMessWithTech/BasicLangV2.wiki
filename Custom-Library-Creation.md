<img src="https://github.com/MaxMessWithTech/BasicLangV2/blob/main/frontend/src/componets/BasicLangLogo.svg" width="60%" />

# Module Template
```
from interpreter.utils import decInterp


class NameOfPackage:
	_declaration = "nameOfPackage("

	def __init__(self, line, headless=False, sendCommandCallback=None) -> None:
		self.line = line
		self.fixedLine = self.fixLine(line)
		self.sendCommandCallback = sendCommandCallback

	# This is called during runtime
	def run(self, varAddCallback, varGetCallback, funcCallback):
		editLine, dataTypes, valid = decInterp.decInterp(self.fixedLine, varGetCallback, self.sendError)

		self.sendCommandCallback("log", editLine[0])

	def fixLine(self, line):
		line = line.replace("\t", "").replace("\n", "")
		for x in range(len(line)):
			if line[::-1][x] == ")":
				break

		return line[:len(line)-x-1].replace(self._declaration, "")

	def sendError(self, msg):
		if self.sendCommandCallback:
			self.sendCommandCallback("error", msg)
		else:
			print(msg)
```

# Backend Functions Description 
## init
### Args
1) line[str]: gives the whole line that the function was declared
2) headless[bool]: show compiler messages, in most cases, this is irrelevant to addon modules 
3) sendCommandCallback[function(cmdType[str], message[str])]: this gives a callback to send something to the web client, or to debug

## run - This gets called during run time, aka when it's time for your module to do things
### Args
1) varAddCallback[function(interpreter.components.var)]: Allows the creation of a var in runtime of script
2) varGetCallback[function(varName[str])]: Function to get a var object based on a name
3) funcCallback: don't use, this is for internal handling 
### Functions
1) decInterp.decInterp[fixedLine, varGetCallback, sendError]: See [Utility File Reference](https://github.com/MaxMessWithTech/BasicLangV2/wiki/Utility-File-Reference#decloration-interpreter)

## fixLine - Removes unnecessary tabs, new lines, and the declaration

## sendError - It sends an error, what more can I say? 
