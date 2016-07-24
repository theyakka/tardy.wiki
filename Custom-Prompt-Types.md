Defining a custom prompt type is a simple as just creating a new `Prompt` instance and configuring the parameters to match your requirements.

As a simple example we will run through through the built-in `YesNoPrompt`.

The `Prompt` itself is defined pretty simply:

```go
func YesNoPrompt(message string, hint string, required Optionality, 
    defaultValue bool) Prompt

Prompt{
    Message:            message,
    ValueHint:          hint,
    DefaultValue:       defaultValue,
    Required:           required,
    RetryIfNoMatch:     true,
    FailIfNoMatch:      true,
    CaseSensitiveMatch: false,
    ValidationFunc: func(prompt *Prompt, value string) (string, Validity) {
        _, validity := isValidYesOrNoValue(value)
        return value, validity
    },
    ValueConverter: func(prompt *Prompt, value string) interface{} {
        return isPositiveStringValue(value, false)
    },
}
```