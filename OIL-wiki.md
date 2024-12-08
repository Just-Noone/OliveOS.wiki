# OIL

Welcome to the wiki

## PRINT

The print command is used in many common programming languages. It outputs text to a console that the developer and users can view.
The OIL programming language supports this command.

---

### Simple print

The syntax is simple and readable. A basic example of this is the print command, shown below:

```py
print ("Hello world")
```
The parameters for a function **MUST** be enclosed by quotation marks, otherwise the OIL parser wont be able to parse it correctly.

After running this function, you will have logged "hello world" to your console successfully

---

### Print variables

The print variables are still easy but more advanced since it allows you to do far more.

To print a variable like "`foo`" we would do the following:
```py
print {foo}
```

> [!IMPORTANT]
> You will need to use vars ([Variables](https://github.com/JustN00ne/OliveOS/wiki/OIL-wiki#variables)) otherwise there will be an error which would say that the variable doesnt exist or is malformed depending on the version of OIL.

---

## Variables

### About variables

Variables are a way to store data and not only reference, but also mutate it later on in the program.

### Creating variables

In order to create a new variable you need to use the syntax below:
```py
var.new ("Variable name") = [value]
```

### Deleting variables

If you are nolonger using a variable and want to clear it from your program's memory, simply use this:
```py
var.delete ("Variable name")
```

### Editing variables

To modify the value of a variable you need to use `var.edit`. This function can only modify variables that already exist, and cannot change a variable if you haven't defined it using `var.set`
```py
var.edit ("Variable name") = [value]
```

## Wait

The command is as simple as it sounds, it waits before executing the next line, for example


```py
print ("Hello, world!")

wait (1)

print ("i waited 1 second!")
```
> [!NOTE]
> Note: The command does not support numbers smaller than 0.001s

***


## Ping

### What is ping?

Ping is a command that calculates how long it took to execute the scripts **BEFORE** it was run and will print out the value in the format below: 

```All code before line [LINE] was executed in [time]s```

To use the ping command, simply type the syntax below:

```py
ping ()
```
