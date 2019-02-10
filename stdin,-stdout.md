# What the hell does it mean
It means that every object can be called with arguments and it will return some result

## Example
`b < a < 5` this means call `a` with argument `5`, if `a` is not defined set it to `5` and then call b with argument reference to `a`, if `b` is not defined set it to reference `a` -> they have now same value

## Or explained in cadump terminology
`b < a < 5` use the stdout of `5` (which is `5`, but value not a reference because constants evaluates always) as a stdin of `a` (but `a` is not defined so set it to `5`) and then use stdout of `a` (which is a reference to `a`) as a stdin ob `b` (but `b` is not defined so set it up to reference the same place in memory)