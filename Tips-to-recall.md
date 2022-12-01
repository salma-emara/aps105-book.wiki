## For code snippets

Further details, [here](https://docs.typo3.org/m/typo3/docs-how-to-document/main/en-us/WritingReST/Reference/Code/Codeblocks.html)

```{code-block} c
<code>
```

This puts code in a code block and highlights variable names because you put `c` next to code-block.

If you want to print line numbers

```{code-block} c
:linenos:
<code>
```
To highlight a particular line, use `:emphasize-lines: 3`, this will highlight line 3 in your code!


``````c`````` works too, but I couldn't find documentation on line numbers and highlighting.

`:caption:` is another handy tool because you can cross-refer to the code elsewhere.
