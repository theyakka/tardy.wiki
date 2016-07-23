Out of the box, Tardy ships with a collection of prompt types that cover most of the common use cases.

## SimplePrompt

The simple prompt allows you to specify a `message` and retrieve a string value in return. There are no restrictions on what the return value can be and no validation is done.

```go
func SimplePrompt(message string, required Optionality, defaultValue string) Prompt
```

You can modify the `required` parameter to be `Required` or `NotRequired`. If it is `Required` then Tardy will re-prompt the user for entry. If it is `NotRequired` the value you set as the `defaultValue` will be used.

**Example(s)**

```go
p := tardy.NewPrompter()
p.Prompt(tardy.SimplePrompt("What is your name?", tardy.Required, ""))
p.Prompt(tardy.SimplePrompt("What is your dog's name?", tardy.NotRequired, "Spot"))
```


## YesNoPrompt

## SingleValuePrompt