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

## Quick word on values

Each `Prompter` instance will keep track of any value that is successfully evaluated (whether it is valid or not valid). You can access the values as a `map` (keyed on the `Message` value) via the `Values` parameter or as an indexed array of the values in the order they were received via the `IndexedValues` parameter.

This is super helpful because you don't need to deal with any return values from the `Prompt` instance but you're totally free to do so.

If at anytime you want to clear these values out, you can use the `ClearValues` function on the `Prompter`.

## Displaying Prompts

Prompts can be displayed two ways: inline or as a group of prompts.

```go
func (pmt *Prompter) Prompt(prompt Prompt) (interface{}, Validity)
```
This function will display a single (inline) `Prompt` and return a value (as determined by the logic of the `Prompt`) and a `Validity` value (`IsValid` or `IsNotValid`). The validity of the return value is, again, determined by the `Prompt` logic.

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

But, what if you just want to collect a whole bunch of static information from the user? Collecting that data with returns each time is a pain. Don't worry, we got you covered.

```go
func (pmt *Prompter) Do(prompts ...Prompt) []map[string]interface{}
```

This function will execute a series of `Prompt` instances sequentially. Each prompt will only appear after the previous `Prompt` has been fully satisfied (including retries). It will return a `map` of the returned values keyed on the `Message` value of each `Prompt`. 

**Example**

```go
p.Do(
  question1, question2, question3,
)
allValues := p.IndexedValues
// do something with allValues
// question1 result = allValues[0], etc
```

Easy, right?

# Prompt

The `Prompt` is where the real configuration happens. Prompts should be looked at as being the instructions to the `Prompter`. They tell the `Prompter` what to do.

So, what options / parameters are available?

Option | Type | Description
--- | --- | ---
Message | `string` | Message that should be displayed to the user
ValueHint | `string` | Short message providing instructions to the user. Should be < 20 chars ideally.
SecureEntry | `bool` | Should the `Prompter` hide the user input while they type? Ideal for passwords.
DefaultValue | `interface{}` | The default value to be returned if `NotRequired` and user enters nothing.
Required | `Optionality` | Is a value entry required? Possible values = `Required` and `NotRequired`.
RetryIfNoMatch | `bool` | If the validation of the entry fails, should the `Prompter` re-prompt for entry?
FailIfNoMatch | `bool` | Should your validation fail if no match was found. *By default this flag does nothing, but provides you with a way to alter your logic if you want to vary up how you deal with bad matches*.
CaseSensitiveMatch | `bool` | Should your validation logic use case sensitive comparisons to determine validity. *By default this flag does nothing, but provides you with a way to alter your logic*.

For the most part these flags will be automatically taken into account by the `Prompter` when it evaluates your `Prompt` configuration. That said, some flags (as indicated above) must be taken into account by the `Prompt` validation logic in order to have any effect. 

## Validation & Conversion 

Prompts can provide validation and type conversion functions. Let's start with *validation*.

The validation function looks like so:

```go
type PromptValueValidator func(*Prompt, string) (string, Validity)
```

This function takes a `string` value and will return a final `string` value and a `Validity` value. This allows you to check the value against your own logic, modify the output (if you want) and return a validation status to the `Prompter` in order to allow for retries, etc. It's a super useful function.

Assuming your entries pass validation, there are times where you don't want to have to do value type conversions over and over (e.g.: YesNo values to `bool` values). This is where the value conversion function comes in handy. It looks like:

```go
type PromptValueConverter func(*Prompt, string) interface{}
```

Its a simple function that is run at the very end of the lifecycle and it takes the final validated string value and converts it to whatever you want via the custom conversion logic you provide.



