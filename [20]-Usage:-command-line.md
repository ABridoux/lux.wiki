The program has two commands: `inject` (default) to inject color marks in an input stream then output it, and `css` to look for tag code blocks in an input HTML file, to inject color marks (span tags) in them.

## `inject` command

You can use it with an input stream or with the `--input | -i` option. You have to specify the data format with the `--format | -f` option.

`cat File.json | lux -f json` is equivalent to `lux -i File.json -f json`

For example, to get information about this repository, and colorise the output, here is the command:

`curl --silent "https://api.github.com/repos/ABridoux/lux/releases/latest" | lux -f json`.

You can also use this command to inject span tags in a html code block with the `--type | -t` option. For example, if you have the following code block:

```xml
<key>properties</key>
<dict>
    <key>Type</key>
    <string>Input</string>
    <key>InputType</key>
    <string>List</string>
    <key>IsAllowed</key>
    <true/>
</dict>
```

By default, the `inject` command will escape HTML special characters. You can deactivate this behaviour with the `--no-escape-html` flag if you already have a HTML-encoded input.
```html
&lt;key&gt;properties&lt;/key&gt;
&lt;dict&gt;
    &lt;key&gt;Type&lt;/key&gt;
    &lt;string&gt;Input&lt;/string&gt;
    &lt;key&gt;InputType&lt;/key&gt;
    &lt;string&gt;List&lt;/string&gt;
    &lt;key&gt;IsAllowed&lt;/key&gt;
    &lt;true/&gt;
&lt;/dict&gt;
```

Then copy it, and run `pbpaste | lux -f plist -t html | pbcopy`. This will copy the following in your clipboard:

```html
<span class="plist-tag">&lt;key&gt;</span><span class="plist-key-name">properties</span><span class="plist-tag">&lt;/key&gt;</span>
<span class="plist-tag">&lt;dict&gt;</span>
    <span class="plist-tag">&lt;key&gt;</span><span class="plist-key-name">Type</span><span class="plist-tag">&lt;/key&gt;</span>
    <span class="plist-tag">&lt;string&gt;</span><span class="plist-key-value">Input</span><span class="plist-tag">&lt;/string&gt;</span>
    <span class="plist-tag">&lt;key&gt;</span><span class="plist-key-name">InputType</span><span class="plist-tag">&lt;/key&gt;</span>
    <span class="plist-tag">&lt;string&gt;</span><span class="plist-key-value">List</span><span class="plist-tag">&lt;/string&gt;</span>
    <span class="plist-tag">&lt;key&gt;</span><span class="plist-key-name">IsAllowed</span><span class="plist-tag">&lt;/key&gt;</span>
    <span class="plist-tag">&lt;true/&gt;</span>
<span class="plist-tag">&lt;/dict&gt;</span>
```

You can then paste it anywhere you want. The list of the default CSS classes can be found on this [page](https://github.com/ABridoux/lux/wiki/CSS-classes).

### Themes
When outputting, you can use a specific theme to match your terminal, with the`--theme` option. Current offered themes:
- dracula
- xcode-light
- xcode-dark

Example

```bash
lux -i script.sh -f zsh --theme dracula
```

## `css` command

This command will take a HTML file as input, parse it to find the `<pre><code class="[FORMAT]">` blocks, and inject the span tags for you to use it in CSS. Let's say that you have an article.html with Plist and Json code blocks in it. To inject the span tags, you would run:

```bash
lux css -i article.html -f plist
```

And then for the Json code blocks:

```bash
lux css -i article.html -f json
```

Finally, to get both formats handled in one line:

```bash
lux css -i article.html -f plist json
```

