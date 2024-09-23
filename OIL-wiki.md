# OIL

Welcome to the wiki

## PRINT

The print command is known in every programming language. It prints out a text into the output or terminal.
The OIL programming language supports this command.

### Simple print

The syntax is easy, ```print ("Hello world")``` would be a basic command of it, the things you want to output **MUST** be enclosed by quotation marks, else the programming language cannot detect it, if you have this step you will have a `Hello world` in your output.

### Print variables

The print variables is still easy but more advanced because you can do far more stuff with it. The syntax has to be enclosed by 2 curly brackets, and no quotation marks. Otherwise the command would be incorrect and would fail. The syntax is built like this: ```print {foo}```. 

> [!IMPORTANT]
> You will need to use vars ([Variables](https://github.com/JustN00ne/OliveOS/wiki/OIL-wiki#variables)) otherwise there will be an error which would say that the variable doesnt exist or is malformed depending on the version of OIL.

## Variables

### About variables

Variables are a essential part in most programming languages, that's why we also included them. They are also very basic and easy to learn with our syntax. They can define scores, tags and even UI. 

### Creating variables

You need to create variables in order to do the rest. The syntax is ```var.new ("Variable name") = [value]```. This an be done infinitely, It can be used in functions like print, which was mentioned before in the print chapter.

### Deleting variables

Its as simple as it sounds, the syntax is ```variable.delete ("Variable name")```, that's all, it´s just all. It just deletes the variable (duh)

### Editing variables

This is basically ```var.new ("Variable name") = [value]``` but instead of ``.new`` its ``.edit``. It works the same as var.new, It only checks if the variable exists already, if not it cannot run.

## Wait

The command is as simple as it sounds, it waits before executing the next line, for example


```Python
print ("Hello, world!")

wait (1)

print ("i waited 1 second!")
```
> [!NOTE]
> Note: The command does not support numbers smaller than 0.001s

***


## Ping

### What is ping?
Ping is a command that calculates how long it took to execute the scripts **BEFORE** the line the script is in, The output will be: 

```All code before line [LINE] was executed in [time]s```

