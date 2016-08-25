<!--- TOC --->
  - [Usage](#usage)
  - [Predefined arguments](#predefined-arguments)
   - [System languages](#system-languages)
   - [System locale](#system-locale)
   - [System keyboards](#system-keyboards)
   - [Core Data options](#core-data-options)
   - [Localised strings options](#localised-strings-options)
  - [Creating custom launch arguments](#creating-custom-launch-arguments)

<!--- TOC --->

### Usage
Use `TestLauncher` in the `setup()` method to configure application settings and launch the application:

```swift
let app = XCUIApplication()
TestLauncher(options: [
    SystemLanguages([.English, .German]),
    SystemLocale(language: .English, country: .Canada),
    SoftwareKeyboards([.EnglishCanada, .GermanGermany])
]).configure(app).launch()
```

### Predefined arguments
AutoMate has predefined launch argument types for most common system launch arguments. Below are shown examples of each of them, with corresponding generated strings that would be set on the `XCUIApplication` instance.

#### System languages
Swift expression | Generated strings
--- | ---
`SystemLanguages([.English, .Polish])` or<br>`[.English, .Polish] as SystemLanguages` | `-AppleLanguages ("pl")`

#### System locale
Swift expression | Generated strings
--- | ---
`SystemLocale(language: .Polish, country: .Poland)` | `-AppleLocale "pl"`

#### System keyboards

Swift expression | Generated strings
--- | ---
`[.Bengali] as SoftwareKeyboards` | `-AppleKeyboards ("bn@hw=Bangla")`
`[.Bengali] as HardwareKeyboards`  | `-AppleKeyboards ("bn@sw=Bengali")`

Keyboards can be also joined together:
~~~swift
var softwareKeyboards: SoftwareKeyboards = [.Bengali]
var hardwareKeyboards: HardwareKeyboards = [.Bengali]

var keyboards = SystemKeyboards(software: softwareKeyboards, hardware: hardwareKeyboards)
//Generated strings: -AppleKeyboards ("bn@sw=Bengali", "bn@hw=Bangla")
~~~

#### Core Data options

Swift expression | Generated strings
--- | ---
`CoreDataOption.SQLDebug(verbosityLevel: .Low)` | `-com.apple.CoreData.SQLDebug "1"`
`CoreDataOption.SQLiteDebugSynchronous(syncing: .Disabled)` | `-com.apple.CoreData.SQLiteDebugSynchronous "1"`
`CoreDataOption.SyntaxColoredLogging` | `-com.apple.CoreData.SyntaxColoredLogging "1"`
`CoreDataOption.MigrationDebug` | `-com.apple.CoreData.MigrationDebug "1"`
`CoreDataOption.ConcurrencyDebug` | `-com.apple.CoreData.ConcurrencyDebug "1"`
`CoreDataOption.SQLiteIntegrityCheck` | `-com.apple.CoreData.SQLiteIntegrityCheck "1"`
`CoreDataOption.ThreadingDebug(verbosityLevel: .Low)` | `-com.apple.CoreData.ThreadingDebug "1"`

#### Localised strings options
Swift expression | Generated strings
--- | ---
`LocalizedStrings.ShowNonLocalizedStrings` | `-NSShowNonLocalizedStrings "1"`
`LocalizedStrings.DoubleLocalizedStrings` | `-NSDoubleLocalizedStrings "1"`



### Creating custom launch arguments
Custom launch argument can be created by implementing `LaunchOption` protocol, on new, or existing type.
~~~swift
struct CustomArgument: LaunchOption {
    var launchArguments: [String]? {
        return ["-MyArgument", "MyValue"]
    }

    var launchEnvironments: [String: String]? {
        return ["CustomVariable": "1"]
    }
}
~~~

For common cases, AutoMate provides helper protocols.

* `LaunchArgumentWithSingleValue` - arguments with single value, like `-Argument 1`
* `LaunchArgumentWithMultipleValues` - arguments with multiple values, like `-Argument ("1", "2")`

These two protocols simplify implementation of new launch arguments by providing default implementations. For example enum values with raw type would be handled automatically.

~~~swift
enum Server: String, LaunchArgumentWithSingleValue, LaunchArgumentValue {
    case Testing, Production
    
    var argumentKey: String {
        return "Server"
    }
}
~~~
Multiple values of launch option would be formatted according to Apple's convention i.e. `-MagicNumbers (1, 2)`:
~~~swift
struct NumbersArgument: LaunchArgumentWithMultipleValues {
    struct Value: LaunchArgumentValue {
        var value: Int
        var launchArgument: String {
            return "\(value)"
        }
    }
    
    let argumentKey = "MagicNumbers"
    var values: [Value]
    
    init(_ values: [Value]) {
        self.values = values
    }
}
~~~
Custom arguments can then be used as follows:
~~~swift
let app = XCUIApplication()
TestLauncher(options: [
    CustomArgument(),
    Server.Testing,
    NumbersArgument([NumbersArgument.Value(value:5)]),
]).configure(app).launch()
~~~