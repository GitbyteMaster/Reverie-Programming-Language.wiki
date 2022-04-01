# 1: Functions
> 1.1: Display Text

Version: `0.0.1`

Syntax:
```
system.write([str/int/var])
```
Example:
```
system.write("hello world!")
```
---
> 1.2: Prompt For Input

Version: `0.0.4`

Syntax:
```
system.input([str/int/var],[*])
```
`*` = Store Input In Existing Variable

Example:
```
var str name = ("empty")
system.input("What's your name?",<name>)
```
---
> 1.3: Delay By Seconds

Version: `0.0.4.1`

Syntax:
```
time.delay([int/var])
```
Example:
```
time.delay(060)
```
---
> 1.4: Create/Set Variables

Version: `0.0.3.1`

Syntax:
```
var [(str)/(int)] [*] = ([str/int/var])
```
`*` = Variable Name

Example:
```
#Variables are announced in other functions like '<*>'
var str variable = ("hello world!")
```
---
> 1.5: Do Mathematical Operation

Version: `0.0.6.1`

Syntax:
```
[([)][int/var][(+)/(-)/(x)][int/var][(])]
```
Example:
```
[5x5]
[<*>+5] #The operation's value is stored in a variable called '*', so these lines are actually '(5*5)+5'
```
---
> 1.7: Read File Content (As Str)

Version: `0.0.8`

Syntax:
```
file.read([*],[**])
```
`*` = File Path

`**` = Store Data in Existing Variable

Example:
```
var str contents = ("empty")
file.read("/Users/*/Desktop/Reverie-Lang/test.rev")
```
---
> 1.8: Open File

Version: `0.0.7.1`

Syntax:
```
file.open([*])
```
`*` = File Path

Example:
```
file.open("/Users/*/Desktop/Reverie-Lang/test.rev")
```
---
> 1.9: Write in File

Version: `0.0.9`

Syntax:
```
file.addln([str/int/var],[*])
```
`*` = File Path

WARNING: This function is still in development and may overwrite file data.

Example:
```
file.addln("Hello from Reverie!","/Users/Reverie/Desktop/Reverie-Lang")
```
---
> 1.10: Return Indexed Character From Argument

Version: `0.1`

Syntax:
```
[([)][int]of[str/int/var][(])]
```
Example:
```
[2of"happy"]
```
---
> 1.11: Create/Set Arrays

Version: `0.1.1`

Syntax:
```
arr {[str/int/var(s)];} = [*]
```
`*` = Array Name
NOTE: Items are separate with commas (`,`)

Example:
```
arr {"a","b","c";} = abc
```
---
> 1.12: Join Values

Version: `0.1.2`

Syntax:
```
add([str/int/var],[*])
```
`*` = Existing Variable

Example:
```
var str hello = ("hello ")
add("world!",<hello>)
```
---
# 2: Datatypes

|Datatype|Definition|Format|Example|
|----------|----------|---------|--------|
|`str`|Basic Text|`"[text]"`|`"text"`|
|`int`|Basic Whole/Negative Numbers|`0[Number]`|`0123`|
|`var [str]`|Announces Value, Relies on Str/Int|`<[Name]>`|`<variable>`|
---
# 3: Controls
> 3.1: Do By Condition

Version: `0.0.5.5`

Syntax:
```
if([condition]){
```
Example:
```
if("a"!="b"){
system.write("Sigh.. my theory was wrong..")
}
```
Statment Conditions:

|Condition|Definition|Format|Example|
|---|---|---------|---|
|`==`|Checks if first argument is equal to second.|`[str/int/var]==[str/int/var]`|"hello"=="hello"|
|`!=`|Checks if first argument _isn't_ equal to second.|`[str/int/var]!=[str/int/var]`|"hello"!="goodbye"|
|`in`|Checks if first argument is in second.|`[str/int/var]in[str/int/var]`|"hello"in"hello world!"|
|`!i`|Checks if first argument _isn't_ in second.|`[str/int/var]!i[str/int/var]`|"hello"!i"hello world!"|
---
> 3.2: Do If Last Condition Wasn't True

Version: `0.0.5.4`

Syntax:
```
}else{
```
Example:
```
if("hello"in"hello world!"){
system.write("hello world!")
}else{
system.write("goodbye!")
}
```
---