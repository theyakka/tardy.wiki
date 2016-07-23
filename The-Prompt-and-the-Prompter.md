The two primary components of Tardy are the `Prompt` and the `Prompter`. The `Prompt` determines what it is that you're going to be presenting to the user and what the acceptable return values will be. The `Prompter` handles the actual legwork of presenting that information to the user and collecting the values.

Let's start with the `Prompter`.

# Prompter

The prompter is the main engine of Tardy. You can create a basic prompter with the following command:

```go
p := tardy.NewPrompter()
```

In reality, the prompter doesn't require any additional configuration. It's a pretty simple mechanism that just displays prompts, deals with re-issuing prompts, and both collects and returns values to your application logic.

That said, you can also configure the following:

Property | Type | Description
--- | ---- | -----
`TrimSpace`    | `bool` | Should the Prompter trim any values of leading & trailing spaces before returning? Default is `true`.
`PromptSuffix` | `string` | Do you want a custom suffix at the end of the prompt messages? Default is a colon followed by two spaces (i.e.: `':  '`).

## Displaying Prompts

Prompts can be displayed two ways:

```go
func (pmt *Prompter) Prompt(prompt Prompt) (interface{}, Validity)
```
This function will display a single `Prompt` and return a value (as determined by the logic of the `Prompt`) and a `Validity` value (`IsValid` or `IsNotValid`). The validity of the return value is, again, determined by the `Prompt` logic.

This function is great for showing single `Prompt` instances and for checking return values in order to create some kind of logic tree where the path is conditional on the value you entered.

**Example**

```go
val, _ := p.Prompt(leftOrRightPrompt)
if val == "left" {
  // ask questions about 'left'
} else {
  // ask questions about 'right'
}
```





# Prompt



