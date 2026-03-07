# Posts, Comments, and Trackbacks

## Writing Posts

### Writing Post Content in Markdown (kramdown)

When creating a post, select "Markdown" as the Markup format to write in kramdown, an extended Markdown syntax.

For detailed syntax, see:
- http://kramdown.rubyforge.org/quickref.html
- http://kramdown.rubyforge.org/syntax.html

### Syntax Highlighting in Code Blocks

In kramdown, you can enable syntax highlighting by specifying a `lang` attribute on code blocks:

```
~~~~
def a
  puts a
end
~~~~
{:lang="ruby"}
```

For supported languages, see:
http://coderay.rubychan.de/
