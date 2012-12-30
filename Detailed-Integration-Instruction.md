# To link your application with the libOHHTTPStubs static library:

1. Add the `OHHTTPStubs.xcodeproj` project to your application workspace, next to your application project
2. Link `libOHHTTPStubs.a` with your application project:
  * _Note: It is preferable to ensure that the target platform is currently set to "iOS Device" at that point, due to the Xcode bug described below that seems to appear mostly when any "iOS Simulator" target is selected._
  * Select your application project in the Project Navigator, then select your target in which you want to use `OHHTTPStubs`
     (for example your Tests target if you will only use `OHHTTPStubs` in your Unit Tests)
  * Go to the "Build Phase" tab and open the "Link Binary With Libraries" phase
  * Use the "+" button to add the `libOHHTTPStubs.a` library to the libraries linked with your project
3. When you need to use `OHHTTPStubs` classes, import the headers using square brackets: `#import <OHHTTPStubs/OHHTTPStubs.h>`

> ### **Important Note**
`OHHTTPStubs` is designed to be used **in test/debug code only**.
**Don't link with it in production code when you compile your final application for the AppStore**.

> _Its code use a private API to build an `NSHTTPURLResponse`, which is not authorized by Apple in applications published on the AppStore. So you will probably only link it with your Unit Tests target, or inside some `#if DEBUG`/`#endif` portions of your code._

# Fixing Xcode4 "Relative to Build Products" bug

Due to a bug in Xcode4, when linking with a library built by another project in the workspace, Xcode do add the library file reference to the project, but **does not always reference its path correctly** (namely "Relative to Build Products") but sometimes relative to some absolute path.

This bug leads to **problems for Xcode to detect implicit dependencies**. Hopefully, it **can be easily fixed**.

* In your **Project Navigator**, under your application project, **select the `libOHHTTPStubs.a` file** reference (that has been added when you added the library to "Link Binary With Libraries" build phase)
* **Check the "Location" dropdown** menu in the File Inspector. If it is **not** referenced as **"Relative to Build Products"**:
  * Change the "Location" dropdown menu to **"Relative to Build Products"**
  * Check that **its relative path is only composed of its name**, and not some strange path containing a lot of "`../../..`" for example.
  * If this is not the case, it may help to remove the library from the application project, ensure that the "iOS Device" target platform is selected (in the menu at the top left of the project window), and only then add it again. (it seems that Xcode have this path bug only when the current target platform is an iOS Simulator?)
  * If this still erroneously references the library with a garbled path, you may have to edit the `project.pbxproj` file of your projet to fix it using your favorite text editor.
* If you have had this bug of the erroneous path when adding the library, Xcode may have added a useless entry in the **"`Library Search Path`"** build setting too, which will contain the absolute path to your `DerivedData` subfolder. You may remove this useless entry.

Hopefully this bug will be fixed in a future version of Xcode4. In the meantime, fixing it this way ensure that the project implicit dependencies are detected correctly.

---

_Note that you may also drag the `.h` & `.m` files of `OHHTTPStubs` directly in your own project instead, instead of link with the static library, but this is generally cleaner to use a separate static library as it avoids messing with your own files specific to your application and makes any update of OHHTTPStubs easier too. Besides, it is the recommanded way in Xcode4, and workspaces are especially designed for this._