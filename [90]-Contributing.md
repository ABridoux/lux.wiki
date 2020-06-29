## Report a bug
Lux  aims to be community project, and anyone is welcome to contribute. As it is still a young project, some bugs may appear, or some text not colorised correctly. If you encounter such problem, please [open a issue](https://github.com/ABridoux/lux/issues) to describe it and try to add a use case to reproduce the bug. Hopefully, it should be resolved in the following release.

## Architecture insights
### Definitions (*Injection folder*)
You will find in the *Injection* folder the classes,structures and protocols used in the injectors implementations. The `InjectionService` is the core of it. It parses a string and split it into matches with the provided regular expression. Then it constructs the new string with the injections. Those injections are specified in a closure.This is where the Injector arrives. Its purpose is to categorise a match and to inject the relevant injection (color, span tag, terminal modifier) in the match. It call the `InjectionService` `inject()` function and make the injection within the dedicated closure.

Each Injector is a subclass of the `BaseInjector` class (which should be abstract if it was possible). This class has several generic types:

- `Cat: Category`. The protocol `Category` has to be implemented by `enum`s most and holds the categories of the match for a specific language.
- `Output: Appendable`. Can be a `String` or a `AttributedString` (which is a wrapper around `NSMutableAttributedString`). The `Appendable` protocol guarantees that the output has an `append()` function and other synthetic sugar around it. This is useful when building the output after having sliced a match into several categories
- `Injection: InjectionType`. This is the type of injection that will be made by the Injector. It can be a `Color` (type alias of `NSColor`/
`UIColor`), a `CSSClass` (type alias of `String`), or a `TerminalModifier` (used to inject colors and other text modifications in the terminal).
- `Injector: InjectorType<Output, Injection>`. This type gather the `Output` and `Injection` to use phantom types when initialising an Injector: `let injector = PlistInjector(type: .terminal)`

The `BaseInjector` offers several builtin functions or variables, to make its subclassing simple. The `inject(in:)` function has especially to be subclassed when the child Injector has to make some modifications. For example, the regular expression to retrieve a program name in Zsh match the string "\`program\`" in "\`program -option option-value\`" because it is needed to know that the word `program` is actually a program and not an option or else. Thus, the `ZshInjector` has to slice the string "\`program" into "\`". - which is categorised as punctuation - and "program" - which is categorised as a program name.

Finally, the `InjectorDelegate` will be useful to an Injector to know what injection to use depending on the match category, but also how to inject, which allows to customise more deeply. It has a generic type `Cat: Category` to follow the Injector `Cat: Category`.

<u>Note</u>: to ensure that an injector and its delegate have the same `Cat` type, and that a delegate with a category (e.g. `Injector<ZshCategory>`) cannot be set as the delegate of an injector for another category (e.g. `PlistInjector`), we have to use generic `structures or classes and not protocol. I would have loved to use protocols but could not find a way to. Let me know if you come up with such a solution!


### Implementation (*InjectorImplementation* folder)
This folder holds all the implementations of Injectors for a specific language. Each folders is dedicated to a language, or one its different version (like enhanced XML). It will contains 3 files at least: the `BaseInjector` subclass, the `Category` enum and the `InjectorDelegate` subclass to go along the `BaseInjector` subclass.
To know more about implementing an Injector, you can read [this page](https://github.com/ABridoux/lux/wiki/%5B30%5D-Add-a-new-language).

## Models
This folder contains the structures, classes or protocols used in many places in the overall project.

### InjectorType
This type is a phantom type ([HWS](https://www.hackingwithswift.com/plus/advanced-swift/how-to-use-phantom-types-in-swift), [Swift by Sundell](https://www.swiftbysundell.com/articles/phantom-types-in-swift/)) and exists to choose a type when initialising an Injector, without specifying all its generic types. Also, the (abstract) class offers a function to inject an injection in a single match (meaning the match corresponds to one category only). Each subclass overrides this function to make the correct injection, like injecting span tags for the HTML injector. Also, each subclass will define the generic types it will use, which fix them for the Injector when its type is set. For example, the Terminal type uses an `String` `Output` and a `TerminalModifier` `InjectionType`.

<u>Note</u>: it took me some time to cope up with those generic types and abstract concept, so do not worry if it does not come at a first glance, and and feel free to reach out to me if you have questions regarding this implementation.