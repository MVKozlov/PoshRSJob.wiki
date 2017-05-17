## Notable fixes and breaking changes in NewParam branch

### 1. Optimization

two code branches merged into one - for "No InputObject" and "Have ImputObject"

### 2. Changes for SingleArgiment in ArgumentList

Short version of Scriptblock used in examples looks like this:
``` powershell
$ScriptBlock = {
    param($par1, $par2)
    function printvalue($p) {
        if ($p -is [array]) {
            '[{0}]' -f (($p | foreach-Object { printvalue $_ }) -join ',')
        }
        else { $p }
    }
    'par1:{0}' -f (printvalue $par1)
    'par2:{0}' -f (printvalue $par2)
}
```

single argument for `-ArgumentList` is a special case because sometimes user want to send array as parameter to scriptblock as a single object.
This should work like this:
``` powershell
$arg1 = 1, 2, 3, 4, 5
$arg2 = 'a', 'b', 'c'

# invalid call
PS C:\> 1 | start-rsjob $scriptblock -ArgumentList ($arg1) | Wait-RSJob | Receive-RSJob
par1:1
par2:2
#two parameters call
PS C:\> 1 | start-rsjob $scriptblock -ArgumentList $arg1, $arg2 | Wait-RSJob | Receive-RSJob
par1:[1,2,3,4,5]
par2:[a,b,c]
# special call - one parameter that should be array
# old way:
PS C:\> 1 | start-rsjob $scriptblock -ArgumentList (,$arg1) | Wait-RSJob | Receive-RSJob
par1:[[1,2,3,4,5]]
par2:
```
The last example clearly shows an error that exists in current implementation - `$par1` get array of array instead of simple array, so if scriptblock tries to use `$par1[2]` it get `$null` value instead of `3`

- #### Proposed changes:
  ArgumentList parameter declared as `[array]`
  This allows free `.Count` property usage in any code portion
  This allows you to do without special processing a single argument and fix error above:

``` powershell
#two parameters call
PS C:\> start-rsjob $scriptblock -ArgumentList $arg1,$arg2 | Wait-RSJob | Receive-RSJob
par1:[1,2,3,4,5]
par2:[a,b,c]
# special call - one parameter that should be array
# new way:
PS C:\> start-rsjob $scriptblock -ArgumentList (,$arg1) | Wait-RSJob | Receive-RSJob
par1:[1,2,3,4,5]
par2:$null
```

### 3. The most questionable part - new parameter handling

There are several methods for calling Start-RSJob:
- without `InputObject` - **Ignore** mode
        ```Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $arguments```
- with `InputObject` as -parameter - **AsArgument** mode
        ``` Start-RSJob -ScriptBlock $ScriptBlock -InputObject $InputObject -ArgumentList $arguments ```
- with `InputObject` through pipeline - **AsPipeline** mode
        ``` $InputObject | Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $arguments ```
- with `InputObject`through pipeline but inside `Foreach-Object` block - **AsIterator** mode
        ``` $InputObject | Foreach-Object { Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $arguments }```
    if last used like
        ``` $InputObject | Foreach-Object { $_.Value | Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $arguments }```
    it clearly fall into **AsPipeline** and `$_` ignored

There are several cases in `$ScriptBLock` itself:
- `$Scriptblock` does not have `param()` block or have empty block
- `$Scriptblock` have `param()` block with parameter definitions

And finally there are several calling cases (I count `$Inputobject` as +1 to `-ArgumentList`), so :
- `$Scriptblock`'s `param()` count lesser than combined `$ArgumentList` count
- `$Scriptblock`'s `param()` count equal to combined `$ArgumentList` count
- `$Scriptblock`'s `param()` count greater than combined `$ArgumentList` count

`Start-RSJob` analyzes input and deside should it insert `$_` variable in `param()` of `$Scriptblock` or not

When describe parameter handling I use this notation:
- `par1:1 par2:2` means that `$par1` parameter get value `1`, `$par2` = `2`
- `par1:[1,2,3]` - `$par1` parameter is array value with 3 elements `1,2,3`
- `par1:[[1,2,3],[1,2,3]]` - `$par1` paramenter is array of array values. 2 elements, each have array with 3 elements inside
- `par1: par2:[] par3:` - `$par1` parameter empty or `$null` value, `$par2` - empty array, `$par3` - empty or `$null`
 - `x0` means there isn't unnamed arguments inside scriptblock (`$args.Count = 0`)
 - `x1:11` means there one unnamed argument inside scriptblock (`$args.Count = 1, $args[0] = 11`)
 - `x2:11:22` means there two unnamed arguments inside scriptblock (`$args.Count = 2, $args[0] = 11, $args[1] = 22`)

Current version have several bugs with this:
 - (imo) even without pipeline current version insert `$_` variable
 - without param() but with 1 arg current version not insert `$_` into `param()` as it should i think
 - with `$data | foreach { Start-RSJob $ScriptBlock }` case it always insert `$_` into param as array (not showed here)

My full testing script https://gist.github.com/MVKozlov/e40e8b5b8d29361cc8eff9d3408ea2b0

#### Current version Results:

undesirable results emphasized

  > `PS> Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $args`

| param() | ArgumentList | Result |
|---|---|---|
param()                   |-args             |   x0
param()                   |-args 1           |   **_:1; x0**
param()                   |-args 1,2         |   x2:1:2
param($par1)              |-args             |   x0
param($par1)              |-args 1           |   par1:1; x0
param($par1)              |-args 1,2         |   **_:1; par1:2; x0**
param($par1)              |-args 1,2,3       |   **_:1; par1:2; x1:3**
param($par1,$par2)        |-args             |   x0
param($par1,$par2)        |-args 1           |   **_:1; x0**
param($par1,$par2)        |-args 1,2         |   **_:1; par1:2; x0**
param($par1,$par2)        |-args 1,2,3       |   **_:1; par1:2; par2:3; x0**
param($par1,$par2)        |-args 1,2,3,4     |   **_:1; par1:2; par2:3; x1:4**
param($par1,$par2,$par3)  |-args             |   x0
param($par1,$par2,$par3)  |-args 1           |   **_:1; x0**
param($par1,$par2,$par3)  |-args 1,2         |   **_:1; par1:2; x0**
param($par1,$par2,$par3)  |-args 1,2,3       |   **_:1; par1:2; par2:3; x0**
param($par1,$par2,$par3)  |-args 1,2,3,4     |   **_:1; par1:2; par2:3; par3:4; x0**
param($par1,$par2,$par3)  |-args 1,2,3,4,5   |   **_:1; par1:2; par2:3; par3:4; x1:5**

 > `PS> '(DATA)'| Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $args`

| param() | ArgumentList | Result |
|---|---|---|
param()                   |-args             |   _:(DATA); x0
param()                   |-args 1           |   **x2:(DATA):1**
param()                   |-args 1,2         |   _:(DATA); x2:1:2
param($par1)              |-args             |   par1:(DATA); x0
param($par1)              |-args 1           |   _:(DATA); par1:1; x0
param($par1)              |-args 1,2         |   par1:(DATA); x2:1:2
param($par1)              |-args 1,2,3       |   par1:(DATA); x3:1:2:3
param($par1,$par2)        |-args             |   _:(DATA); x0
param($par1,$par2)        |-args 1           |   _:(DATA); par1:1; x0
param($par1,$par2)        |-args 1,2         |   _:(DATA); par1:1; par2:2; x0
param($par1,$par2)        |-args 1,2,3       |   _:(DATA); par1:1; par2:2; x1:3
param($par1,$par2)        |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; x2:3:4
param($par1,$par2,$par3)  |-args             |   _:(DATA); x0
param($par1,$par2,$par3)  |-args 1           |   _:(DATA); par1:1; x0
param($par1,$par2,$par3)  |-args 1,2         |   _:(DATA); par1:1; par2:2; x0
param($par1,$par2,$par3)  |-args 1,2,3       |   _:(DATA); par1:1; par2:2; par3:3; x0
param($par1,$par2,$par3)  |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; par3:3; x1:4
param($par1,$par2,$par3)  |-args 1,2,3,4,5   |   _:(DATA); par1:1; par2:2; par3:3; x2:4:5

#### New version with fixed bugs:

  > `PS> Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $args`

| param() | argumentList | Result |
|---|---|---|
param()                   |-args             |   x0
param()                   |-args 1           |   **x1:1**
param()                   |-args 1,2         |   x2:1:2
param($par1)              |-args             |   x0
param($par1)              |-args 1           |   par1:1; x0
param($par1)              |-args 1,2         |   **par1:1; x1:2**
param($par1)              |-args 1,2,3       |   **par1:1; x2:2:3**
param($par1,$par2)        |-args             |   x0
param($par1,$par2)        |-args 1           |   **par1:1; x0**
param($par1,$par2)        |-args 1,2         |   **par1:1; par2:2; x0**
param($par1,$par2)        |-args 1,2,3       |   **par1:1; par2:2; x1:3**
param($par1,$par2)        |-args 1,2,3,4     |   **par1:1; par2:2; x2:3:4**
param($par1,$par2,$par3)  |-args             |   x0
param($par1,$par2,$par3)  |-args 1           |   **par1:1; x0**
param($par1,$par2,$par3)  |-args 1,2         |   **par1:1; par2:2; x0**
param($par1,$par2,$par3)  |-args 1,2,3       |   **par1:1; par2:2; par3:3; x0**
param($par1,$par2,$par3)  |-args 1,2,3,4     |   **par1:1; par2:2; par3:3; x1:4**
param($par1,$par2,$par3)  |-args 1,2,3,4,5   |   **par1:1; par2:2; par3:3; x2:4:5**

 >  `PS> '(DATA)' | Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $args`

| param() | ArgumentList | Result |
|---|---|---|
param()                   |-args             |   _:(DATA); x0
param()                   |-args 1           |   **_:(DATA); x1:1**
param()                   |-args 1,2         |   _:(DATA); x2:1:2
param($par1)              |-args             |   par1:(DATA); x0
param($par1)              |-args 1           |   _:(DATA); par1:1; x0
param($par1)              |-args 1,2         |   par1:(DATA); x2:1:2
param($par1)              |-args 1,2,3       |   par1:(DATA); x3:1:2:3
param($par1,$par2)        |-args             |   _:(DATA); x0
param($par1,$par2)        |-args 1           |   _:(DATA); par1:1; x0
param($par1,$par2)        |-args 1,2         |   _:(DATA); par1:1; par2:2; x0
param($par1,$par2)        |-args 1,2,3       |   _:(DATA); par1:1; par2:2; x1:3
param($par1,$par2)        |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; x2:3:4
param($par1,$par2,$par3)  |-args             |   _:(DATA); x0
param($par1,$par2,$par3)  |-args 1           |   _:(DATA); par1:1; x0
param($par1,$par2,$par3)  |-args 1,2         |   _:(DATA); par1:1; par2:2; x0
param($par1,$par2,$par3)  |-args 1,2,3       |   _:(DATA); par1:1; par2:2; par3:3; x0
param($par1,$par2,$par3)  |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; par3:3; x1:4
param($par1,$par2,$par3)  |-args 1,2,3,4,5   |   _:(DATA); par1:1; par2:2; par3:3; x2:4:5

#### NewParam Variant:
This code variant not insert data from `$InputObject` into `$_` when params count lesser then combined args count. (i.e. not only for `param($singleparameter)` case)

Changed behaviour emphasized

 > `PS> '(DATA)' | Start-RSJob -ScriptBlock $ScriptBlock -ArgumentList $args`

| param() | ArgumentList | Result |
|---|---|---|
param()                   |-args             |   _:(DATA); x0
param()                   |-args 1           |   **_:(DATA); x1:1**
param()                   |-args 1,2         |   _:(DATA); x2:1:2
param($par1)              |-args             |   par1:(DATA); x0
param($par1)              |-args 1           |   _:(DATA); par1:1; x0
param($par1)              |-args 1,2         |   **_:(DATA); par1:1; x1:2**
param($par1)              |-args 1,2,3       |   **_:(DATA); par1:1; x2:2:3**
param($par1,$par2)        |-args             |   **par1:(DATA); x0**
param($par1,$par2)        |-args 1           |   **par1:(DATA); par2:1;x0**
param($par1,$par2)        |-args 1,2         |   _:(DATA); par1:1; par2:2; x0
param($par1,$par2)        |-args 1,2,3       |   _:(DATA); par1:1; par2:2; x1:3
param($par1,$par2)        |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; x2:3:4
param($par1,$par2,$par3)  |-args             |   **par1:(DATA); x0**
param($par1,$par2,$par3)  |-args 1           |   **par1:(DATA); par2:1; x0**
param($par1,$par2,$par3)  |-args 1,2         |   **par1:(DATA); par2:1;par3:2; x0**
param($par1,$par2,$par3)  |-args 1,2,3       |   _:(DATA); par1:1; par2:2; par3:3; x0
param($par1,$par2,$par3)  |-args 1,2,3,4     |   _:(DATA); par1:1; par2:2; par3:3; x1:4
param($par1,$par2,$par3)  |-args 1,2,3,4,5   |   _:(DATA); par1:1; par2:2; par3:3; x2:4:5

so... new **Ignoree** never insert `$_` (as it should I think) and other modes insert `$_` when there is not enough `param()` to hold all passed `arguments`

> old text in revision 3