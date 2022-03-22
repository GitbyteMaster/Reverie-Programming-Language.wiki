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
[<*>+5] #The operation's value is stored in a variable called '*', so these lines are actually '(5*5)+5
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
# Datatypes

|Datatype|Definition|Format|Example|
|----------|----------|---------|--------|
|`str`|Basic Text|`"[text]"`|`"text"`|
|`int`|Basic Whole/Negative Numbers|`0[Number]`|`0123`|
|`var [str]`|Announces Value, Relies on Str/Int|`<[Name]>`|`<variable>`|