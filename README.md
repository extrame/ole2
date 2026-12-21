# ole2
Microsoft Compound Document File Format library in Golang

## Maintenance status

A change in my job means I no longer work with compound document files as often as before, which has made maintaining this library difficult. Thanks to AI, I'm picking the work up again: a new round of fixes for the long-standing issues and pull requests in this repository is on the way.

## Downstream projects

Projects built on this library:

- [xls](https://github.com/extrame/xls) reads BIFF5, BIFF7 and BIFF8 workbooks and
  writes BIFF8.
- [ppt](https://github.com/extrame/ppt) (beta) extracts the text of PowerPoint
  97-2003 presentations. It handles text only, and its API may change.
- [doc](https://github.com/extrame/doc) (beta) extracts the text of Word 97-2003
  documents. It handles text only, and its API may change.

## Writing

**Writer** builds a compound document from in memory streams:

```go
w := ole2.NewWriter()
if err := w.CreateStream("Workbook", data); err != nil {
	return err
}
if err := w.WriteTo(file); err != nil {
	return err
}
```

Streams smaller than 4096 bytes are placed in the mini stream and the rest in
regular sectors, which is where a reader looks for them: the cutoff is part of
the format, not a choice of the writer. Stream names are unique case
insensitively and may not contain `/`, `\`, `:` or `!`.
