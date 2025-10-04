## SYNOPSIS
Asserts that an object contains a specified method.

## SYNTAX

```
Assert-ObjectMethod [-Method] <String> [-Actual] <Object> [-Because <String>] [-Each]
 [<CommonParameters>]
```

## DESCRIPTION
The `Assert-ObjectMethod` command verifies that an object contains a
specified method.
This is commonly used in unit testing scenarios to
verify object structure and ensure that required methods are available
on objects before attempting to invoke them.

## EXAMPLES

### EXAMPLE 1
```
Assert-ObjectMethod -Actual $myObject -Method 'ToString'
```

This example asserts that the object in `$myObject` has a method named
'ToString'.
If the method does not exist, an error is thrown.

### EXAMPLE 2
```
$myObject | Assert-ObjectMethod -Method 'GetHashCode'
```

This example demonstrates pipeline usage.
The object `$myObject` is piped
to `Assert-ObjectMethod` and checked for a method named 'GetHashCode'.

### EXAMPLE 3
```
Assert-ObjectMethod -Method 'Connect' -Actual $connection -Because 'the connection object should support Connect method'
```

This example asserts that `$connection` has a method named 'Connect',
providing a reason for the assertion.

### EXAMPLE 4
```
$collection | Assert-ObjectMethod -Method 'Add'
```

This example verifies that a collection object has an 'Add' method,
which is useful when you need to ensure you can add items to a collection.

### EXAMPLE 5
```
$arrayOfObjects | Assert-ObjectMethod -Method 'ToString' -Each
```

This example asserts that each object in the piped array has a 'ToString'
method.
The `-Each` parameter enables element-by-element checking.

## PARAMETERS

### -Actual
The object to be inspected for the method.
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
When specified and the input is an array, asserts that each element in
the array has the specified method.
Without this parameter, the assertion
checks the array object itself.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Method
The name of the method to assert exists on the object.

```yaml
Type: String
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
### Accepts any object via the pipeline for method inspection.
## OUTPUTS

### None
### This command does not return any output on success.
## NOTES

## RELATED LINKS




