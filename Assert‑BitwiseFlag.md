## SYNOPSIS
Asserts that a value has specific bitwise flags set.

## SYNTAX

### Default (Default)
```
Assert-BitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>]
 [<CommonParameters>]
```

### EachAny
```
Assert-BitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each] [-Any]
 [<CommonParameters>]
```

### EachAll
```
Assert-BitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each] [-All]
 [<CommonParameters>]
```

### EachDefault
```
Assert-BitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each]
 [<CommonParameters>]
```

## DESCRIPTION
The `Assert-BitwiseFlag` command verifies that an integer value has
specific bitwise flags set.
This is commonly used in unit testing
scenarios to verify enum flags, permission masks, file attributes,
and other bitwise operations.

## EXAMPLES

### EXAMPLE 1
```
Assert-BitwiseFlag -Actual 7 -Expected 4
```

This example asserts that the value 7 (binary: 111) has the flag 4
(binary: 100) set.
This will pass because 7 -band 4 equals 4.

### EXAMPLE 2
```
$fileAttributes | Assert-BitwiseFlag -Expected [System.IO.FileAttributes]::ReadOnly
```

This example demonstrates pipeline usage with enum flags.
The file
attributes value is checked for the ReadOnly flag.

### EXAMPLE 3
```
Assert-BitwiseFlag -Actual $permissions -Expected 0x04 -Because 'execute permission should be set'
```

This example asserts that the permissions value has the execute bit
(0x04) set, providing a reason for the assertion.

### EXAMPLE 4
```
@(7, 15, 23) | Assert-BitwiseFlag -Expected 4 -Each -All
```

This example asserts that all values in the array have the flag 4 set.
The `-Each -All` combination checks every element.

### EXAMPLE 5
```
@(1, 7, 3) | Assert-BitwiseFlag -Expected 4 -Each -Any
```

This example asserts that at least one value in the array has the flag 4
set.
This will pass because 7 has the flag 4 set.

## PARAMETERS

### -Actual
The value to be inspected for the bitwise flag.
This parameter accepts
pipeline input.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -All
When used with -Each, requires that all elements in the array have the
specified flag set.
This is the default behavior when -Each is used
without -Any.

```yaml
Type: SwitchParameter
Parameter Sets: EachAll
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Any
When used with -Each, requires that at least one element in the array
has the specified flag set.
Cannot be used together with -All.

```yaml
Type: SwitchParameter
Parameter Sets: EachAny
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Because
An optional reason or explanation for the assertion.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Each
When specified and the input is an array, the command iterates through
each element in the array.
Use with -All or -Any to specify validation
requirements.
Without this parameter, the assertion checks the array
object itself.

```yaml
Type: SwitchParameter
Parameter Sets: EachAny, EachAll, EachDefault
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Expected
The bitwise flag(s) to assert are set on the value.
Can be an integer
or an enum value.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Object
### Accepts any integer or enum value via the pipeline for bitwise inspection.
## OUTPUTS

### None
### This command does not return any output on success.
## NOTES

## RELATED LINKS




