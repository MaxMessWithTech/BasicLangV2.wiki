<img src="https://github.com/MaxMessWithTech/BasicLangV2/blob/main/frontend/src/componets/BasicLangLogo.svg" width="60%" />

# Getting Started

If you're self-hosting read the [README.md](https://github.com/MaxMessWithTech/BasicLangV2/blob/main/README.md) to find instructions for installation and running.

## Get your account set up
**If you don't have an account**, press the join button at the top right of the page. From there enter your name, email, and password and press join. This should redirect you to the "/editor" page, but if it doesn't, then there's probably already an account with that email. 

**If you already have an account**, press the login button at the top right of the page. From there enter your credentials. This should redirect you to the "/editor" page.

## Tour of the interface
<img src="https://github.com/MaxMessWithTech/BasicLangV2/blob/main/wikiImgs/BasicLangEditorGuide.svg" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="60%" />

1) **File Button** - When clicked, shows options like "open", "new", and "save"
2) **Logout Button** - When clicked, it will redirect you to the login page
3) **Code Editor** - This is where you type your code
4) **Start Button** - This will start your code, and make it run
5) **Stop Button** - This will stop your code [Is currently not implemented]
6) **Select Log Button** - This shows the log on the right
7) **Select Output Button** - This shows the output on the right (for the draw function)
8) **Control Panel** - This is where you see both the log and the output depending on what is selected
9) **File Name** - Shows the current file name

## Write Your First Basic Lang Script!
```
run:
	print("Hello World")
```

### Why does this work?
Well, in Basic Lang, you always have one key element: the **run** function. **The run function is ALWAYS REQUIRED** and it will give you an error saying: _"[COMPILER at BASE] RUN FUNCTION NEVER FOUND"_. Only things at or above the indention level after the run function will be called, _unlike most other languages, in Basic Lang, everything MUST but in a function if you want to call it. The interpreter will **IGNORE** all code outside of the run function or called functions (as you'll see later)_ **_In summary, the run function is always called at the start of execution of the code_**

_If you're new to programming, a function is essentially a part of code that does the things inside of it. You'll see that in more detail as you get further in this tutorial._ 

Then we also have "print("Hello World")". This line calls the print function, whatever gets passed to the print function will be put in the log. (Make sure you've selected the log tab). Notice how there is 1 indention level following the "run:" declaration, the interpreter will read everything following the "run:" declaration above the indention level of 1, and will be read until the indention drops to less than 1. * Note: an indention is when you press your tab button, **note that it must be a tab press and cannot be spaces**. 

## Add your first function!
```
function:
	print("Hello World")

run:
	function()
```
### Why does this work?
At the top, there's a declaration
