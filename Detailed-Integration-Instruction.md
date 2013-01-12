# To link your application with the libOHHTTPStubs static library:

1. Add the `OHHTTPStubs.xcodeproj` project to your application workspace, next to your application project
2. Build the library once for the "iOS Device" destination _(if you skipt this, you will likely have the Xcode4 bug described below)_
3. Link `libOHHTTPStubs.a` with your application project:
  * Select your application project in the Project Navigator, then select your target in which you want to use `OHHTTPStubs`
     (for example **your Tests target** if you will only use `OHHTTPStubs` in your Unit Tests)
  * Go to the "Build Phase" tab and open the "Link Binary With Libraries" phase
  * Use the "+" button to add the `libOHHTTPStubs.a` library to the libraries linked with your project
4. Select the `libOHHTTPStubs.a` file reference that has been added to your application projet, and change the "Location" dropdown
  (in the "File Inspector" pane) to "Relative to Build Products" if it is not already.
5. Add the relative path to `OHHTTPStubs` headers (something like `"../OHHTTPStubs"` probably) to your "Header Search Path" Build Settings
6. When you need to use `OHHTTPStubs` classes, import the headers as usual, using `#import "OHHTTPStubs.h"`

# Fixing Xcode4 "Relative to Build Products" bug

Due to a bug in Xcode4, when linking with a library built by another project in the workspace, Xcode do add the library file reference to the project, but **does not always reference its path correctly** (namely "Relative to Build Products") but sometimes relative to some absolute path.

This bug leads to **problems for Xcode to detect implicit dependencies**. Hopefully, it **can be easily fixed**.

First, if you followed steps above, especially steps 2 and 4, you should have work around this bug and be good to go. If not, here is a definitive fix for this problem:

* In the Finder, right-clic on your application's xcodeproj project file and select "Show Package Contents"
* Double-clic on the `"project.pbxproj"` file inside that project bundle to open it (or open it with your favorite text editor)
* In this text file, locate the occurrences of `"libOHHTTPStubs.a"` in the `"PBXFileReference" section`. You should find a line like this (probably with another id instead of the `097935A1161B654E006DB5D5` below):

    ```
097935A1161B654E006DB5D5 /* libOHHTTPStubs.a */ = {isa = PBXFileReference; lastKnownFileType = archive.ar; path = "../../...<somegarbage>.../libOHHTTPStubs.a"; sourceTree = BUILT_PRODUCTS_DIR; };
```

* Fix the "path = " part of this line to only be `path = "libOHHTTPStubs.a";`
* Make sure too that the end is `sourceTree = BUILT_PRODUCTS_DIR;` and not other value for `sourceTree`
* Save and close the `project.pbxproj` file

_Note: You don't even have to close your project/workspace in Xcode while you do those steps to fix the `project.pbxproj` file!_

### Private API Warning

`OHHTTPStubs` is designed to be used **in test/debug code only**.
**Don't link with it in production code when you compile your final application for the AppStore**.

> _Its code use a private API to build an `NSHTTPURLResponse`, which is not authorized by Apple in applications published on the AppStore.
So you will probably only link it with your Unit Tests target, or inside some `#if DEBUG`/`#endif` portions of your code._

### CocoaPods

`OHHTTPStubs` is referenced in `CocoaPods`, so if you use CocoaPods you can add `pod OHHTTPStubs` to your Podfile instead of following the above instructions.

Be careful anyway to include it only in your test targets, or only use its symbols in `#if DEBUG` portions,
so that its code (and the private API it uses) is not included in your release for the AppStore, as explained above.

---

_Note that you may also drag the `.h` & `.m` files of `OHHTTPStubs` directly in your own project instead, instead of link with the static library, but this is generally cleaner to use a separate static library as it avoids messing with your own files specific to your application and makes any update of OHHTTPStubs easier too. Besides, it is the recommanded way in Xcode4, and workspaces are especially designed for this._