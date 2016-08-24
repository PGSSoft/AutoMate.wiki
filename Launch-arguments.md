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
#### System languages
Swift expression | Generated strings
--- | ---
`SystemLanguages([.English, .Polish])` | `"-AppleLanguages", "(\"pl\")"`

#### System locale
Swift expression | Generated strings
--- | ---
`SystemLocale(language: .Polish, country: .Poland)` | `"-AppleLocale", "\"pl\""]`

#### System keyboards

Swift expression | Generated strings
--- | ---
`HardwareKeyboards([HardwareKeyboard.Bengali])` | `"-AppleKeyboards", "(\"bn@hw=Bangla\")"`
`SoftwareKeyboards([HardwareKeyboard.Bengali])` | `"-AppleKeyboards", "(\"bn@sw=Bengali\")"`

Keyboards can be also joined together:
~~~swift
SystemKeyboards(
    software:HardwareKeyboards([HardwareKeyboard.Bengali]), 
    hardware: HardwareKeyboards([HardwareKeyboard.Bengali])
) //Generated strings: "-AppleKeyboards", "(\"bn@sw=Bengali\", \"bn@hw=Bangla\")"
~~~

#### Core Data debugging

Swift expression | Generated strings
--- | ---
`CoreDataOption.SQLDebug(verbosityLevel: .Low)` | `"-com.apple.CoreData.SQLDebug", "\"1\""`
`CoreDataOption.SQLiteDebugSynchronous(syncing: .Disabled)` | `"-com.apple.CoreData.SQLiteDebugSynchronous", "\"1\""`
`CoreDataOption.SyntaxColoredLogging` | `"-com.apple.CoreData.SyntaxColoredLogging", "\"1\""`
`CoreDataOption.MigrationDebug` | `"-com.apple.CoreData.MigrationDebug", "\"1\""`
`CoreDataOption.ConcurrencyDebug` | `"-com.apple.CoreData.ConcurrencyDebug", "\"1\""`
`CoreDataOption.SQLiteIntegrityCheck` | `"-com.apple.CoreData.SQLiteIntegrityCheck", "\"1\""`
`CoreDataOption.ThreadingDebug(verbosityLevel: .Low)` | `"-com.apple.CoreData.ThreadingDebug", "\"1\""`

#### Localised strings debugging
Swift expression | Generated strings
--- | ---
`LocalizedStrings.ShowNonLocalizedStrings` | `"-NSShowNonLocalizedStrings", "\"1\""`
`LocalizedStrings.DoubleLocalizedStrings` | `"-NSDoubleLocalizedStrings", "\"1\""`




### Creating custom launch arguments
Custom launch argument can be created by implementing `LaunchOption` protocol, on new, or existing type.
~~~swift
struct CustomArgument: LaunchOption {
    var launchArguments: [String]? {
        return ["MyArgument"]
    }

    var launchEnvironments: [String: String]? {
        return ["CustomVariable": "1"]
    }
}
~~~

For common cases, AutoMate provides helper protocols.

* `LaunchArgumentWithSingleValue` - arguments with single value, like `-Argument 1`
* `LaunchArgumentWithSingleValue` - arguments with multiple values, like `-Argument ("1", "2")`

These two protocols by default provide some of the required implementation. Example:

~~~swift
struct ServerArgument: LaunchArgumentWithSingleValue {
    enum Server: String, LaunchArgumentValue {
        case Testing, Production
    }

    var argumentKey: String {
        return "Server"
    }

    var value: LaunchArgumentValue {
        return Server.Production
    }
}

struct NumbersArgument: LaunchArgumentWithMultipleValues {
    struct Value: LaunchArgumentValue {
        var value: Int
        var launchArgument: String {
            return "\(value)"
        }
    }

    init(_ values: [Value]) {
        self.values = values
    }

    var values: [Value]

    var argumentKey: String {
        return "MagicNumbers"
    }
}
~~~