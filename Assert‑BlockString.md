## SYNOPSIS
Asserts that a string, here-string, or array of strings matches the expected
value.

## SYNTAX

```
Assert-BlockString [-Actual] <Object> [-Expected] <Object> [-Because <String>] [-Highlight <String>]
 [-NoHexOutput] [<CommonParameters>]
```

## DESCRIPTION
The `Assert-BlockString` command compares a string, here-string, or array of
strings against an expected string, here-string, or array of strings.
If
they are not identical, it throws an error that includes the hex output.
The comparison is case-sensitive.
It is commonly used in unit testing
scenarios to verify the correctness of string outputs at the byte level.

## EXAMPLES

### EXAMPLE 1
```
Assert-BlockString -Actual 'hello', 'world' -Expected 'Hello', 'World'
```

This example asserts that the array of strings 'hello' and 'world' matches
the expected array of strings 'Hello' and 'World'.
If the assertion fails,
an error is thrown.

### EXAMPLE 2
```
'hello', 'world' | Assert-BlockString -Expected 'Hello', 'World'
```

This example demonstrates the usage of pipeline input.
A string array containing
'hello' and 'world' are piped to `Assert-BlockString` and compared with the
expected string array containing 'Hello' and 'World'.
If the assertion fails,
an error is thrown.

## PARAMETERS

### -Actual
The actual string, here-string, or array of strings to be compared with
the expected value.
This parameter accepts pipeline input.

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

### -Expected
The expected string, here-string, or array of strings that the actual value
should match.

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

### -Highlight
An optional ANSI color code to highlight the difference between the expected
and actual strings.
The default value is '31m' (red text).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 31m
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoHexOutput
Specifies whether to omit the hex columns and output only the character groups.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Object
### Accepts strings or arrays of strings via the pipeline.
## OUTPUTS

### None. This command does not return any output on success.
## NOTES
TODO: Is it possible to rename the command to `Should-BeBlockString`?
Pester
handles commands with the `Should` verb; however, it is unclear if this issue
can be resolved here.
See:
https://github.com/pester/Pester/commit/c8bc9679bed19c8fbc4229caa01dd083f2d03d4f#diff-b7592dd925696de2521c9b12b966d65519d502045462f002c343caa7c0986936
and
https://github.com/pester/Pester/commit/c8bc9679bed19c8fbc4229caa01dd083f2d03d4f#diff-460f64eafc16facefbed201eb00fb151c75eadf7cc58a504a01527015fb1c7cdR17

## RELATED LINKS




