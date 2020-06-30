## Usage
To use an injector, instantiate it by specifying the type of the injector (terminal, html, app).

```swift
let injector = PlistInjector(type: .terminal)
```
You can then simply use the injector to modify the desired string:

```swift
let colorisedText = injector.inject(in: text)
```

The output type will depend on the injector type. The terminal and html injectors will output a string, whereas the app injector will output an `AttributedString`, which is a wrapper around `NSAttributedString`.

Doing so, the injectors will inject default strings or colors in the text. For example, the Xml css classes injector will inject four classes: `xml-tag`, `xml-key`, `xml-header` and `xml-comments` while the Plist css injector will inject 5: `plist-tag`, `plist-key-name` and `plist-key-value`, `plist-header` and `plist-comments`. The same goes for terminal colors or NSColor/UIColor.

## Customisation
There are two levels of customisation to use **Lux**. The first allows you to change what will be injected in the text: the color for example, or the name of the CSS class. You  do that by subclassing a specific Delegate class and overriding the desired function, like the one to determine the terminal modifier which will be injected. Then you provide an instance of this delegate when instantiating the injector. The second level lets you modify the way the injection is made. 

### First customisation level


It is possible to customise this behavior. This is the first customisation level. An `Injector` has a delegate, which you can use to change the injection (terminal modifier, css class, NSColor/UIColor) which will be injected, as well as how it is injected.

You can subclass a delegate class associated to a data format. All delegates have the same optional functions, while the `Category` they hold is different. For example, to change the colors set to the attributed strings in JSON data with an iOS app, you could write:

```swift
class JSONColorDelegate: JSONDelegate {

    override func color(for category: ZshCategory) -> Color {
        switch category {
        case .punctuation:
            return .systemPink
        case .keyName:
            return .systemTeal
        case .keyValue:
            return .label
        }
    }
}

let injector = JSONInjector(type: .app, delegate: JSONDelegateColor())
let colorisedText = injector.inject(in: text)
```

You can also add a static variable to use your delegate in a nicer way:

```swift
extension JSONDelegate {
    static var customTheme: JSONDelegate { JSONColorDelegate() }
}

let injector = JSONInjector(type: .app, delegate: .customTheme)
```

#### Use a theme
You can use a theme for the delegate when instantiating the Injector, by specifying it:

```swift
let injector = SwiftInjector(type: .terminal, delegate: .dracula)
```

Or by using the `theme(:)` static function with a value in the `ColorTheme` enum. This enum exists to provide a unified way to choose a theme among the available ones and for any injector:

```swift
let injector = ZshInjector(type: .terminal, delegate: .theme(.dracula))
//or
let theme = ColorTheme.dracula
let injector = ZshInjector(type: .terminal, delegate: .theme(theme))
```


You can find the appropriate background color of a theme through the Injector after having instantiated it:

```swift
let injector = ZshInjector(type: .app, delegate: .dracula)
view.backgroundColor = injector.backgroundColor
```

#### Automatic dark and light modes colors
Lux default themes are all crafted for the light mode. Thus, other themes can be used for the dark mode.
From macOS 10.15 and iOS 13, you can use a closure to instantiate a `NSColor` ([link](https://developer.apple.com/documentation/appkit/nscolor/3294481-init)) or `UIColor` ([link](https://developer.apple.com/documentation/uikit/uicolor/3238041-init)) depending on the current light/dark mode. This is useful if you want to provide automatic light and dark mode for your code. Here we use the default color theme for light mode and Dracula for the dark mode:

```swift
class ZSHColorDelgate: ZshDelegate {
    override func color(for category: ZshCategory) -> Color {
        UIColor(dynamicProvider: { (trait) -> UIColor in
            if trait.userInterfaceStyle == .dark {
                return ZshDelegate.dracula.color(for: category)
            } else {
                return super.color(for: category)
            }
        })
    }
}
```

### Second  customisation level

Also, you could go further and choose how to modify a string match associated to a category with the following  function.

```swift
class SwiftColorDelegate: SwiftDelegate {

    override func inject<Output: Appendable, Injection: InjectionType>(
        _ category: SwiftCategory,
        in injectorType: InjectorType<Output, Injection>,
        _ match: String) -> Output {
        
        guard injectorType is Html else { //only change the HTML behavior
            return super.inject(category, in: injectorType, match)
        }

        // inject mark rather than span
        return Output("<mark class=\(category.cssClass)>\(match)</mark>")
    }
}

let injector = SwiftInjector(type: .app, delegate: SwiftColorDelegate())
textView.attributedText = injector.inject(in: text).nsAttributedString
```

<br />

## File injection

You can also use the `FileInjectionService` to inject colors in a HTML file `<pre><code>` blocks, passing a list of injectors as a parameter:

```swift
let injectedHTML = try FileInjectionService.inject(in: input, using: [SwiftInjector(type: .html), ZshInjector(type: .html])
```

The function will search for any `<pre><code>` tag with a class corresponding to one of the languages, then use the appropriate injector to inject colors in the code block. The classes to use for a language name are `[language]`, `lang-[language]` and `language-[language]`. For example:

```html
<pre><code class="zsh">
echo "Test"
</code></pre>
```

You can add a specific name to be recognised to the injector `languageIdentifiers` attribute.