This is just a random (and randomly ordered) collection of guidelines on how to write an article:

* Start with an outline, and expand on that.
* Write in [Markdown](http://daringfireball.net/projects/markdown/).
* Upload your images somewhere (e.g. with [CloudApp](http://www.getcloudapp.com)), we'll make sure to pull them into our website assets folder once we publish the articles.
* If you want to link to another article in the same issue, use `/issue-XX/FILENAME.html` as the link target. If you are unsure, write something like `TODO: add link to other article` as your link target.
* Follow the same Markdown metadata structure as the other articles, e.g. [like this article](https://raw.githubusercontent.com/objcio/articles/master/2014-05-08-interactive-animations.md).
* Work with pull requests (see [Robb's example](https://github.com/objcio/articles-private/pull/1) for a great example) (Note: this is the private articles repo, if you're not contributing you can't see this, sorry).
* Read the [[Style Guide|Style-Guide]].
* If applicable, create a sample project, and put it in its own repo. We'll then fork it with the objc.io github account.

## Markdown Tips

* The highest heading level in your article should be `<h2>` (`##` in Markdown). You don't need to include the title of the article itself, it will be added by our template later.
* If you use identifier names in your body text (such as class and method names), wrap them in backticks: \`NSObject\` becomes `NSObject`.

### Markdown Extensions

In addition to the [standard Markdown syntax](http://daringfireball.net/projects/markdown/), our Markdown parser supports fenced code blocks, footnotes and tables:

### Footnotes

This is a sentence that should have a footnote.\[^1] This is the next sentence.

\[^1]: This is the footnote text.

This is the next paragraph.

### Fenced Code Blocks

Three backticks specify a fenced code block. You can (and should) specify the language:

<pre>
```swift
let a = 5
println("a is \(a)")
```
</pre>

becomes:

```swift
let a = 5
println("a is \(a)")
```

### Tables

<pre>
| header 1 | header 2 |
| -------- | -------- |
| cell 1   | cell 2   |
| cell 3   | cell 4   |
</pre>

becomes:

| header 1 | header 2 |
| -------- | -------- |
| cell 1   | cell 2   |
| cell 3   | cell 4   |

