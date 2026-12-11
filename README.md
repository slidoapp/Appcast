# Appcast library

> Sparkle uses appcasts to get information about software updates.
> An appcast is an RSS feed with some extra information for Sparkle’s purposes.

## About

Appcast library is a Swift package to work with Sparkle compatible appcast files.


## Installation

Requires Swift 5.10 or 6.1 (Xcode 16.4 or newer).


### Swift Package Manager

Add Appcast as a dependency to your project:

```swift
// Package.swift

import PackageDescription

let package = Package(
    name: "YourProjectName",
    dependencies: [
        .package(url: "https://github.com/slidoapp/Appcast.git", from: "1.0.0"),
    ]
)
```


## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to learn how
to report issues and send pull requests, and follow the
[Code of Conduct](CODE_OF_CONDUCT.md) in all project spaces. Report security
issues as described in [SECURITY.md](SECURITY.md) instead of opening a public
issue.


## License

Licensed under [MIT License](LICENSE.txt).  
Source code is based on [Sparkle 2 project](https://sparkle-project.org).
