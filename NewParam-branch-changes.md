## Notable fixes and breaking changes in NewParam branch

This branch have several fixes and breaking changes that I want to discuss before merging.

When describe parameter handling I use this notation:
- `par1:1 par2:2` means that `$par1` parameter get value `1`, `$par2` = `2`
- `par1:[1,2,3]` - `$par1` parameter is array value with 3 elements `1,2,3`
- `par1:[[1,2,3],[1,2,3]]` - `$par1` paramenter is array of array values. 2 elements, each have array with 3 elements inside
- `par1: par2:[] par3:$null` - `$par1` parameter empty or `$null` value, `$par2` - empty array, `$par3` - explicit `$null` notation

Scriptblock used in examples below looks like this:
``` powershell
$ScriptBlock = {
    param($par1, $par2)
    function printvalue($p) {
        if ($p -eq $null) { '$null' }
        elseif ($p -is [array]) {
            '[{0}]' -f (($p | foreach-Object { printvalue $_ }) -join ',')
        }
        else { $p }
    }
    'par1:{0}' -f (printvalue $par1)
    'par2:{0}' -f (printvalue $par2)
}
```

### 1. Optimization

two code branches merged into one - for "No InputObject" and "Have ImputObject"

### 2. Changes for SingleArgiment in ArgumentList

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
The last example clearly shows an error that exists in old implementation - `$par1` get array of array instead of simple array, so if scriptblock tries to use `$par1[2]` it get `$null` value instead of `3`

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

I build mode/parameter table below to illustrate changes.
 - **`Inp`** table column === `$InputObject`
 - `$par1 .. $par10` === `$par1,$par2,$par3,$par4,$par5,$par6,$par7,$par8,$par9,$par10`
 - **Mode** column - show like `Start-RSJob` deal with recived parameters
 - **Ignore** mode should be in rows (looks like there is no input object), but I show it in column like other modes for better comparison. Just imagine that *Inp* column empty when look at **Ignore** column
 - **AsArgument** and **AsPipeline** have the same output, thus combined in one column
 - `_:111` means that `$_` variable inserted in `param()` and its value - 111
 - `x0` means there isn't unnamed arguments inside scriptblock (`$args.Count = 0`)
 - `x1:11` means there one unnamed argument inside scriptblock (`$args.Count = 1, $args[0] = 11`)
 - `x2:11:22` means there two unnamed arguments inside scriptblock (`$args.Count = 2, $args[0] = 11, $args[1] = 22`)
 - `par1:11` and arrays like in above examples
 - filled parameters delimited with `';'`, so `_:123;par1:123:par2:[1,2,3]:x2:a:[b,c]` means:  
   + $_ presented but $null
   + $par1 = 123
   + $par2 = array with values 1,2,3
   + $args.Count = 2
   + $args[0] = 'a'
   + $args[1] = array with values 'b','c'
 - Changed behaviour is _emphasized_
 
Now `Start-RSJob` insert `$_` if `$ArgumentList.Count != Param().Count`. Like this:

| Param()           | Inp | ArgumentList                       | Ignore                           | AsArgument / AsPipeline                     | AsIterator |
|-------------------|-----|------------------------------------|----------------------------------|---------------------------------------------|-----------:|
| ()                | -   | -                                  | x0                               | \_:                                         | *\_:[]*
| ()                | 111 | -                                  | -                                | \_:111                                      | *the*
| ()                | 111 | 11                                 | *\_:11*                          | *x2:111:11*                                 | *same*
| ()                | 111 | [11,12,13]                         | *\_:[\[11,12,13\]]*                | *x2:111:[\[11,12,13\]\]*                       | *excepting*
| ()                | 111 | 11,22                              | x2:11:21                         | \_:111; x2:11:21                            | *the*
| ()                | 111 | [11,12,13], [21,22,23]             | x2:[11,12,13]:[21,22,23]         | \_:111; x2:[11,12,13]:[21,22,23]            | *fact*
| ($par1)           | 111 | -                                  | -                                | par1:111                                    | *that*
| ($par1)           | 111 | 11                                 | par1:11                          | \_:111; par1:11                             | *the*
| ($par1)           | 111 | [11,12,13]                         | *par1:[\[11,12,13\]]*              | *\_:111; par1:[\[11,12,13\]]*                 | *first*
| ($par1)           | 111 | 11,22                              | *\_:11; par1:21*                 | *par1:111; x2:11:21*                        | *parameter*
| ($par1)           | 111 | [11,12,13], [21,22,23]             | *\_:[11,12,13]; par1:[21,22,23]* | *par1:111; x2:[11,12,13]:[21,22,23]*        | *is*
| ($par1,$par2)     | 111 | -                                  | -                                | *\_:111*                                    | *always*
| ($par1,$par2)     | 111 | 11                                 | *\_:11*                          | *\_:111;par1:11*                            | *an*
| ($par1,$par2)     | 111 | [11,12,13]                         | *\_:[\[11,12,13]\]*                | *\_:111;par1:[\[11,12,13]\]*                  | *array*
| ($par1,$par2)     | 111 | 11,22                              | *\_:11; par1:21*                 | \_:111; par1:11; par2:21                    | *like*
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23]             | *\_:[11,12,13]; par1:[21,22,23]* | \_:111; par1:[11,12,13]; par2:[21,22,23]    | *in*
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23], [31,32,33]             | *\_:[11,12,13]; par1:[21,22,23]; par2:[31,32,33]*                  | \_:111; par1:[11,12,13]; par2:[21,22,23]; x1:[31,32,33]                       | *first*
| ($par1 .. $par10) | 111 | [11,12,13], [21,22,23], [31,32,33], [41,42,43] | *\_:[11,12,13]; par1:[21,22,23]; par2:[31,32,33]; par3:[41,42,43]* | *\_:111; par1:[11,12,13]; par2:[21,22,23]; par3:[31,32,33]; par4:[41,42,43]*  | *cell*

Proposed changes: `$_` should be inserted only if combined `$ArgumentList` count greater than `param()` count and there is an `$InputObject`.  
The only caveat here - the case:  
`$null | Foreach-Object { Start-RSJob $ScriptBlock }` will work like  
`Start-RSJob $ScriptBlock` - i.e. without arguments at all.

| Param()           | Inp | ArgumentList                       | Ignore                             | AsArgument / AsPipeline                     | AsIterator |
|-------------------|-----|------------------------------------|------------------------------------|---------------------------------------------|------------|
| ()                | -   | -                                  | x0                                 | \_:                                         | _same_
| ()                | 111 | -                                  | -                                  | \_:111                                      | _same_
| ()                | 111 | 11                                 | *x1:11*                            | *\_:111; x1:11*                             | _same_
| ()                | 111 | [11,12,13]                         | *x1:[11,12,13]*                    | *\_:111; x1:[11,12,13]*                     | _same_
| ()                | 111 | 11,22                              | x2:11:21                           | \_:111; x2:11:21                            | _same_
| ()                | 111 | [11,12,13], [21,22,23]             | x2:[11,12,13]:[21,22,23]           | \_:111; x2:[11,12,13]:[21,22,23]            | _same_
| ($par1)           | 111 | -                                  | -                                  | par1:111                                    | _same_
| ($par1)           | 111 | 11                                 | par1:11                            | \_:111; par1:11                             | _same_
| ($par1)           | 111 | [11,12,13]                         | *par1:[11,12,13]*                  | *\_:111; par1:[11,12,13]*                   | _same_
| ($par1)           | 111 | 11,22                              | *par1:11; x1:21*                   | *\_:111; par1:11;x1:21*                     | _same_
| ($par1)           | 111 | [11,12,13], [21,22,23]             | *par1:[11,12,13]; x1:[21,22,23]*   | *\_:111; par1:[11,12,13]; x1:[21,22,23]*    | _same_
| ($par1,$par2)     | 111 | -                                  | -                                  | *par1:111*                                  | _same_
| ($par1,$par2)     | 111 | 11                                 | *par1:11*                          | *par1:111; par2:11*                         | _same_
| ($par1,$par2)     | 111 | [11,12,13]                         | *par1:[11,12,13]*                  | *par1:111; par2:[11,12,13]*                 | _same_
| ($par1,$par2)     | 111 | 11,22                              | *par1:11; par2:21*                 | \_:111; par1:11; par2:21                    | _same_
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23]             | *par1:[11,12,13]; par2:[21,22,23]* | \_:111; par1:[11,12,13]; par2:[21,22,23]    | _same_
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23], [31,32,33]             | *par1:[11,12,13]; par2:[21,22,23]; x1:[31,32,33]*                    | \_:111; par1:[11,12,13]; par2:[21,22,23]; x1:[31,32,33]                        | _same_
| ($par1 .. $par10) | 111 | [11,12,13], [21,22,23], [31,32,33], [41,42,43] | *par1:[11,12,13]; par2:[21,22,23]; par3:[31,32,33]; par4:[41,42,43]* | *par1:111; par2:[11,12,13]; par3:[21,22,23]; par4:[31,32,33]; par5:[41,42,43]* | _same_

---
In general, if we sum up, and exclude [\[double array\]] fix, the changes will be:

| Param()           | Inp | ArgumentList                       | Old Ignore                     | New  Ignore                            | Old AsArgument                            | New AsArgument      |
|-------------------|-----|------------------------------------|--------------------------------|----------------------------------------|-------------------------------------------|---------------------|
| ()                | 111 | 11                                 | \_:11                          | x1:11                                  | x2:111:11                                 | \_:111; x1:11
| ()                | 111 | [11,12,13]                         | \_:[11,12,13]                  | x1:[11,12,13]                          | x2:111:[11,12,13]                         | \_:111; x1:[11,12,13]
| ($par1)           | 111 | 11,22                              | \_:11; par1:21                 | par1:11; x1:21                         | par1:111; x2:11:21                        | \_:111; par1:11;x1:21
| ($par1)           | 111 | [11,12,13], [21,22,23]             | \_:[11,12,13]; par1:[21,22,23] | par1:[11,12,13]; x1:[21,22,23]         | par1:111; x2:[11,12,13]:[21,22,23]        | \_:111; par1:[11,12,13]; x1:[21,22,23]
| ($par1,$par2)     | 111 | -                                  |                                |                                        | \_:111                                    | par1:111
| ($par1,$par2)     | 111 | 11                                 | \_:11                          | par1:11                                | \_:111;par1:11                            | par1:111; par2:11
| ($par1,$par2)     | 111 | [11,12,13]                         | \_:[11,12,13]                  | par1:[11,12,13]                        | \_:111;par1:[11,12,13]                    | par1:111; par2:[11,12,13]
| ($par1,$par2)     | 111 | 11,22                              | \_:11; par1:21                 | par1:11; par2:21
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23]             | \_:[11,12,13]; par1:[21,22,23] | par1:[11,12,13]; par2:[21,22,23]
| ($par1,$par2)     | 111 | [11,12,13], [21,22,23], [31,32,33]             | \_:[11,12,13]; par1:[21,22,23]; par2:[31,32,33]                  | par1:[11,12,13]; par2:[21,22,23]; x1:[31,32,33]
| ($par1 .. $par10) | 111 | [11,12,13], [21,22,23], [31,32,33], [41,42,43] | \_:[11,12,13]; par1:[21,22,23]; par2:[31,32,33]; par3:[41,42,43] | par1:[11,12,13]; par2:[21,22,23]; par3:[31,32,33]; par4:[41,42,43] | \_:111; par1:[11,12,13]; par2:[21,22,23]; par3:[31,32,33]; par4:[41,42,43] | par1:111; par2:[11,12,13]; par3:[21,22,23]; par4:[31,32,33]; par5:[41,42,43]

so... new **Ignore** never insert `$_` (as it should I think) and other **As**Modes insert `$_` when there is not enough `param()` to hold all passed `arguments`

>###### ...huh, where is my beer... :-)
