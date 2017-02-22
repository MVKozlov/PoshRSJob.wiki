For returning error details: https://github.com/proxb/PoshRSJob/issues/20


```
   if ($_.HasErrors) {
        $_ | select -ExpandProperty Error | % { throw $_ }
    }
    else {
        $_.Output
    }
```