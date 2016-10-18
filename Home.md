# DemoKit Library

DemoKit demos are just normal JavaScript modules. They automatically are passed through Babel and support [Generic JSX](http://tolmasky.com/2016/03/24/generalizing-jsx/). A "demokit" library is also made available with many built-in utilities:

* `require("demokit")` - [Base utilities](Base-Utilities)
* `require("demokit/window/*")` - [Built-in Windows](Built-in-Windows)
* `require("demokit/mouse")` - [Controlling the mouse](Controlling-the-Mouse)
* `require("demokit/keyboard")` - [Simulating keyboard commands](Simulating-Keyboard-Commands)
* `require("demokit/execute")` - [Executing arbitrary JavaScript](Executing-Arbitrary-JavaScript)

# Usage

```
$ demokit new my-demo
$ demokit ./my-demo/index.js
```

The `new` command will create a template project for you. Simply edit the index.js, or add more files, and then run using the demokit command.