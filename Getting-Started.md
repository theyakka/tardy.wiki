# Whats Included?

What can tardy do? Lots!

- Simple, straightforward prompt mechanism
- Per-prompt return values or catch-all so you can check all prompts at the end
- Built in `Prompt` types for common use-cases
  - Open-ended string values
  - Yes / No values
  - Pick from list of possible values
- Retry values that don't meet criteria or are not supplied (if not optional)
- Optionality and default prompt values
- Case sensitive (or insensitive) matching
- Extensible `Prompt` struct so you're not constrained when you need a custom input type with the following features:
  - Prompt validation function
  - Value conversion function (from string to whatever you want)

# Installing

To install, run:

```
go get -u github.com/goposse/tardy
```

You can then import tardy using:

```
import github.com/goposse/tardy
```

You should be good to go!