# 1: Functions
> 1.1: Display Text

Version: `Build 0.0.1`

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

Version: `Build 0.0.4`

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
var str variable = ("hello world!")
```
---
> Do Mathematical Operation

Version: `0.0.6.1`