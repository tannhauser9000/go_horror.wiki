Several functions in GoLang native `strings` package make new slice, which might be hard to be GCed.

For example, `strings.Split(string, string)`.