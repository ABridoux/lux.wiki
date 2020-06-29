This page describes the default CSS classes **Lux** will inject.

## Xml

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| xml-tag | Any tag identified with its brackets | `<people>` or `</people>`|
| xml-key | A string between an opening and closing tag | `<tag>key-name</tag>`|
| xml-header | Tag on the top of a file, most often enclosed by `<? ?>` | `<?xml version="1.0" encoding="UTF-8"?>`|
| xml-comment | A string between `<!-- -->` | `<!-- Comment -->`|

## Xml enhanced

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| xml-opening-tag | Opening tag between brackets | `<people>`|
| xml-closing-tag | Closing tag between brackets (without the `/` slash sign | `</people>`|
| xml-punctuation |Xml brackets or slash | `<`, `/`, `>`|
| xml-key | A string between an opening and closing tag | `<tag>key-name</tag>`|
| xml-header | Tag on the top of a file, most often between`<? ?>` | `<?xml version="1.0" encoding="UTF-8"?>`|
| xml-comment | A string between `<!-- -->` | `<!-- Comment -->`|

## Plist

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| plist-tag |  Tag with its brackets | `<key>`, `</dict>`|
| plist-key-name |  Key name between key tags | `<key>key-name</key>`|
| plist-key-value | Key value between value tags  | `<string>Hello</string>`, `<real>2.5</real>`|
| plist-header | Tag on the top of a file, between `<? ?>`, `<! >`. | `<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">`, `<plist version="1.0">`|
| plist-comment | A string between `<!-- -->` | `<!-- Comment -->`|

## Json

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| json-key-name | Key name when working with dictionaries | `key-name: key-value`|
| json-key-value | Single value inside associated to a key name, or in a dictionary or an array | `key-name: key-value`, `score: [ key-value-1, key-value-2 ]` |
| json-punctuation | A square or curl bracket, a coma, a double quote or two points. For String values, the double quote is part of the value so it is not treated as punctuation | `:`, `"`, `{` |

## Zsh

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| zsh-program | A program which will execute a command | `echo`, `/bin/bash`|
| zsh-option-flag | An option or flag specified with one or two hyphen | `-ls`, `--verbose`|
| zsh-command-option-value | An option value or a program command | filename in `cat filename`. load in `launchctl load`|
| zsh-punctuation | A punctuation symbol | `{`, `]`, `;`|
| zsh-variable | A variable while being defined or reused | `variable=$( program command )`, `echo "$variable"`|
| zsh-keyword |A Zsh keyword | `if`, `foreach` |
| zsh-string | A string with singe or double quotes | `'Hello you!'`, `"Evil bulgroz"`|
| zsh-comment | A comment starting with `#` | `# This is a comment`|

## Swift

| Css class | Explanation | Example |
|:-:|:-:|:-:|
| swift-keyword | A keyword | `if`, `let`, `@available` |
| swift-string | Part of a string literal | `"This is a string"` |
| swift-type | A reference to a type | `String`, `CustomType` |
| swift-call | A call to a function or method | `function()` |
| swift-number | A number, either integer of floating point | `3`, `4.0` |
| swift-comment | A comment, either single or multi-line | `// comment` |
| swift-property | A property being accessed | `object.property` |
| swift-dotAccess |  A symbol being accessed through dot notation | `.myCase` |
| swift-preprocessing |  A preprocessing symbol | `#if` |
| swift-[custom] |  A custom token type, containing an arbitrary string | |


