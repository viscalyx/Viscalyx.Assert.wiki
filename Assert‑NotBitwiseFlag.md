## SYNOPSIS
Asserts that a value does not have specific bitwise flags set.

## SYNTAX

### Default (Default)
```
Assert-NotBitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>]
 [<CommonParameters>]
```

### EachAny
```
Assert-NotBitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each] [-Any]
 [<CommonParameters>]
```

### EachAll
```
Assert-NotBitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each] [-All]
 [<CommonParameters>]
```

### EachDefault
```
Assert-NotBitwiseFlag [-Expected] <Object> [-Actual] <Object> [-Because <String>] [-Each]
 [<CommonParameters>]
```

## DESCRIPTION
The `Assert-NotBitwiseFlag` command verifies that an integer value does
not have specific bitwise flags set.
This is commonly used in unit
testing scenarios to verify enum flags, permission masks, file attributes,
and other bitwise operations.

## EXAMPLES

### EXAMPLE 1
```
Assert-NotBitwiseFlag -Actual 3 -Expected 4
```

This example asserts that the value 3 (binary: 011) does NOT have the
flag 4 (binary: 100) set.
This will pass because 3 -band 4 equals 0.

### EXAMPLE 2
```
$fileAttributes | Assert-NotBitwiseFlag -Expected [System.IO.FileAttributes]::Hidden
```

This example demonstrates pipeline usage with enum flags.
The file
attributes value is checked to ensure the Hidden flag is not set.

### EXAMPLE 3
```
Assert-NotBitwiseFlag -Actual $permissions -Expected 0x02 -Because 'write permission should not be set for read-only user'
```

This example asserts that the permissions value does not have the write bit
(0x02) set, providing a reason for the assertion.

### EXAMPLE 4
```
@(1, 2, 3) | Assert-NotBitwiseFlag -Expected 4 -Each -All
```

This example asserts that all values in the array do not have the flag 4
set.
The `-Each -All` combination checks every element.

### EXAMPLE 5
```
@(7, 7, 7) | Assert-NotBitwiseFlag -Expected 4 -Each -Any
```

This example asserts that at least one value in the array does not have
the flag 4 set.
This will fail because all values (7) have the flag 4 set.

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
When used with -Each, requires that all elements in the array do not have
the specified flag set.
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
does not have the specified flag set.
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
The bitwise flag(s) to assert are not set on the value.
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




