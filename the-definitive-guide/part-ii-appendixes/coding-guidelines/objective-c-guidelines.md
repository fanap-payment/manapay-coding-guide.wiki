This style guide outlines the coding conventions for Manapay.

## Naming Conventions
Apple naming conventions should be adhered to wherever possible, especially those related to [memory management rules](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html) ([NARC](https://stackoverflow.com/questions/2865185/do-you-need-to-release-parameters-of-methods-at-the-end-of-them-in-objective-c/2865194#2865194)).

Long, descriptive method and variable names are good.

```objc
UIButton *settingsButton; // Preferred
UIButton *setBut; // Not Preferred:
```

A three letter prefix should always be used for class names and constants, however may be omitted for Core Data entity names. For any official raywenderlich.com books, starter kits, or tutorials, the prefix 'RWT' should be used.

Constants should be camel-case with all words capitalized and prefixed by the related class name for clarity.

```objc
static NSTimeInterval const RWTTutorialViewControllerNavigationFadeAnimationDuration = 0.3; // Preferred
static NSTimeInterval const fadetime = 1.7; // Not Preferred:
```


