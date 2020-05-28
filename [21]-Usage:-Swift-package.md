They are two levels of customisation to use **Lux**. The first uses the default `Injector` classes. You can customise the injection in a closure called each time a match is found. By implementing the corresponding delegate of the `Injector`, you can either specify the string that will be used by the `Injector` when modifying the match, or modify the match directly. The second let you modify directly a match. For each format, two injectors exist today: a css classes injector to inject css classes into the string and one to insert terminal colors.

#### First customisation level
To use them, instantiate one format injector, specifying the type of the text.

```swift
let injector = PlistInjector(type: .plain)
```
The text type can take `plain` and `html` options. You can then simply use the injector to modify the desired string:

```swift
let colorisedText = injector.inject(in: text)
```

Doing so, the injectors will inject default strings in the text. For example, the Xml css classes injector will inject four classes: `xml-tag`, `xml-key`, `xml-header` and `xml-comments` while the Plist css injector will inject 5: `plist-tag`, `plist-key-name` and `plist-key-value`, `plist-header` and `plist-comments`. The same goes for terminal colors.

It is possible to customise this behavior. This is the first customisation level. An `Injector` has a delegate, which you can use to change the string (or color for attributed strings) which will be injected, as well as how it is injected.

You can subclass a delegate class associated to a data format. All delegates have the same optional functions, while the `Category` they hold is the only difference. For example, to change the colors set to the attributed strings in Json data with an iOS app, you could write:

```swift
class JSONDelegateColor: JSONDelegate {
    override func color(for category: JSONCategory) -> Color {
        switch category {
        case .punctuation:
            return UIColor.systemPink
        case .keyName:
            return UIColor.systemTeal
        case .keyValue:
            return UIColor.label
        }
    }
}

let injector = JSONInjector(target: .plain, delegate: JSONDelegateColor())
let colorisedText = injector.inject(in: text)
```

Also, you could go a bit further and choose how to modify the match associated to the category with the following  function (optional). It will pass the string to be injected as a parameter, as it does for the default function.

```swift
class JSONDelegateColor: JSONDelegate {
    override func inject(_ category: JSONCategory, in type: TextType, _ text: String) -> String {
        let stringToInject = injection(for: category, type: type) // other optional function
            
        switch type {
        case .plain:
            return stringToInject + text + Colors.terminalReset
        case .html:
            return #"<span class="\#(stringToInject)">\#(text)</span>"#
        }
	}
}

let injector = JSONInjector(target: .plain, delegate: JSONDelegateColor())
let colorisedText = injector.inject(in: text)
```

#### Second  customisation level
If the delegate pattern does not suit your need, or if you need to customise more deeply, you can call the `Injector` service directly. It will take three parameters:
- `text` which is the text in which to inject strings
- `pattern` which is a `RegexPattern`. A wrapper around `String` to make it more specific. It is the pattern used by the regular expression to find matches
- `injectionClosure` to let you specify how to modify a match when the regular expression finds one

> Thanks to [John Sundell](https://github.com/JohnSundell) for the idea with the [Ink](https://github.com/JohnSundell/Ink) library!

You can subclass the `BaseInjector<Cat: Category>` class to use its built-in functions, or make your own class or struct to implement the `Injector` protocol.

For example, here is the quite simple implementation of `XMLInjector` which subclasses the `BaseInjector<Cat: Category>`:

```swift
public final class XMLInjector: BaseInjector<XMLCategory> {

    override var defaultLanguageIdentifiers: Set<String> { ["xml", "language-xml", "lang-xml"] }
    override var plainRegexPattern: RegexPattern { .plainXml }
    override var htmlRegexPattern: RegexPattern { .htmlXml }

    override public init(type: TextType, delegate: BaseInjector<XMLCategory>.Delegate = XMLDelegate()) {
        super.init(type: type, delegate: delegate)
    }
}
