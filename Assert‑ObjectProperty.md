## SYNOPSIS
Asserts that an object contains a specified property and optionally that
the property has a specified value.

## SYNTAX

### AssertProperty (Default)
```
Assert-ObjectProperty [-Property] <String> [-Actual] <Object> [-Because <String>]
 [<CommonParameters>]
```

### AssertValue
```
Assert-ObjectProperty [-Property] <String> [-Actual] <Object> [-Value] <Object> [-Because <String>]
 [<CommonParameters>]
```

## DESCRIPTION
The `Assert-ObjectProperty` command verifies that an object contains a
specified property.
It can optionally also verify that the property has
a specific value.
This is commonly used in unit testing scenarios to
verify object structure and property values.

## EXAMPLES

### EXAMPLE 1
```
Assert-ObjectProperty -Actual $myObject -Property 'Enabled'
```

This example asserts that the object in `$myObject` has a property named
'Enabled'.
If the property does not exist, an error is thrown.

### EXAMPLE 2
```
Assert-ObjectProperty -Actual $myObject -Property 'Enabled' -Value $true
```

This example asserts that the object in `$myObject` has a property named
'Enabled' with the value `$true`.
If the property does not exist or the
value does not match, an error is thrown.

### EXAMPLE 3
```
$myObject | Assert-ObjectProperty -Property 'Status' -Value 'Running'
```

This example demonstrates pipeline usage.
The object `$myObject` is piped
to `Assert-ObjectProperty` and checked for a property named 'Status' with
the value 'Running'.

### EXAMPLE 4
```
Assert-ObjectProperty -Property 'Count' -Actual $collection -Value 5 -Because 'the collection should contain exactly 5 items'
```

This example asserts that `$collection` has a property named 'Count' with
the value 5, providing a reason for the assertion.

## PARAMETERS

### -Actual
The object to be inspected for the property.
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

### -Property
The name of the property to assert exists on the object.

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

### -Value
The expected value of the property.
If specified, the assertion will
check both property existence and value equality.

```yaml
Type: Object
Parameter Sets: AssertValue
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Object
###     Accepts any object via the pipeline for property inspection.
## OUTPUTS

### None
###     This command does not return any output on success.
## NOTES

## RELATED LINKS




