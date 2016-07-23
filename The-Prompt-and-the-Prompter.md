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




# Prompt



