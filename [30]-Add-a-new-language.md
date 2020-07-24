If you are willing to add a new language, here is the best way to do it.

## Git
You will have to [open a issue](https://github.com/ABridoux/lux/issues) with the *enhancement* label and the title "[Language] support" (e.g. "Go support"). Then clone the repository in order to implement the injector, and create a new branch named *feature/[issue-number]-[language]-support* like *feature/22-zsh-support* from *develop*. Once your branch is ready, you can [open a pull request](https://github.com/ABridoux/lux/pulls) and tag a code contributor to review it.

## Implementation

First, create the `Category` enum which will hold all the possible categories of the language. Example:

```swift
/// Categories for matches in a Plist format
public enum PlistCategory: Category {

    // MARK: - Constants

    /// A Plist tag between brackets like `<key>` or `</dict>`
    case tag(String)
    /// A Plist key name between key tags like `<key>keyName</key>`
    case keyName(String)
    /// A Plist key value between value tags like `<string>Hello</string>` or `<real>2.5</real>`
    case keyValue(String)
    /// A Plist  comment `<!-- Comment -->`
    case comment
    /// A Plist  header `<? ?>`
    case header
}
```

You will have to specify three variables to be compliant with the protocol `Category`: `cssClass: String`, `terminalModifier: String` and `color: Color`. `Color` is a typealias to remove the hassle of switching between `NSColor` and `UIColor`.
Also, you will have to provide the `init(from:)` initialiser but you can fill it with a stub value yet before specifying the language regular expression.

Now, you will have to find the correct regular expression to split the code into the right pieces to try to categorise them. This is certainly the hardest part. You will then have to provide it in a `RegexPattern` object:

```swift
extension RegexPattern {
    static let htmlXml = RegexPattern(#"&lt;("[^"]*"|'[^']*'|[^&]*)+&gt;"#, type: .html)
    static let plainXml = RegexPattern(#"<("[^"]*"|'[^']*'|[^<^>])+>"#, type: .plain)
}
```

If your regular expression contains HTML special characters ("&", "<", ">"), please provide two patterns: one for plain text and the other for HTML.

Finally, you will have to implement a specific `BaseInjector` subclass (which is generic). The `BaseInjector` class has default `inject(in: _:)` function which you can override to execute specific manipulations required by the language. For example:

```swift
public final class XMLEnhancedInjector<Output: Appendable, Injection: InjectionType, InjType: InjectorType<Output, Injection>>: BaseInjector<XMLEnhancedCategory, Output, Injection, InjType> {

    // MARK: - Properties

    override var plainRegexPattern: RegexPattern { .plainXml }
    override var htmlRegexPattern: RegexPattern { .htmlXml }

    // MARK: - Initialisation

    override public init(type: InjType, delegate: Delegate = XMLEnhancedDelegate(), languageName: String = "xml") {
        super.init(type: type, delegate: delegate, languageName: languageName)
    }

    // MARK: - Functions

    override func inject(_ category: XMLEnhancedCategory, in match: String) -> Output {
        switch category {

        case .openingTag(let tag), .closingTag(let tag):

            var openingBracket = type.textType.openingBracket
            let closingBracket = type.textType.closingBracket
            if case XMLEnhancedCategory.closingTag = category {
                openingBracket.append("/") // add the closing slash for closing tags
            }

            var injectedOutput = delegate.inject(.punctuation, in: type, openingBracket)
             injectedOutput += delegate.inject(category, in: type, tag)
             injectedOutput += delegate.inject(.punctuation, in: type, closingBracket)

            return injectedOutput

        default:
            return delegate.inject(category, in: type, match)
        }
    }
}
```

Here we add a slash to closing tags in XML because the regular expression used do not retrieve them.

The `Output` type is what the Injector will output and is a protocol to gather `String` and `AttributedString` (which is a wrapper around `NSMutableString`). The `Injection` is another protocol to gather specific injections types that can be used: `TerminalModifier`, `CSSClass` and `Color`.

Finally (for real this time!), you should declare a `typealias` for the `InjectorDelegate<Category>` that you Injector will deal with:

```swift
public typealias XMLEnhancedDelegate = InjectorDelegate<XMLEnhancedCategory>
```

Lastly, you can override the function `inject(inEscapedHTMLEntities:)` if you need it. This is the function called by the `BaseInjector` after it has escaped the HTML entities in the text, if specified with the call to `escapeHTML()`. This option is only available when working with HTML injectors.

Regarding the delegate, the conformance to use color themes is explained in an upcoming wiki page.

## Testing
When implementing a new language Injector, it is more than recommended for your pull request to be validated to have several integration tests for your Injector. For data languages, . You will have to provide input string/files and their expected output in HTML and terminal. You can take a look at how this is done for the Zsh tests.
