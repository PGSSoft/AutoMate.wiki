Overview of extensions to `XCUIElement` provided by AutoMate.
#### Table of contents
* [`var isVisible : Bool`](#var-isvisible--bool)
* [`func swipe(from startVector: CGVector, to stopVector: CGVector)`](#func-swipefrom-startvector-cgvector-to-stopvector-cgvector)
* [`func swipe(to element: XCUIElement, avoidKeyboard: Bool)`](#func-swipeto-element-xcuielement-avoidkeyboard-bool)

#### Snippets

##### `var isVisible : Bool`

~~~swift
let button = app.buttons.element
button.tap()
XCTAssertTrue(button.isVisible)
~~~

`isVisible` indicates if element element exists and is hittable. There are cases where checking only `hittable` property is not working as expected.


##### `func swipe(from startVector: CGVector, to stopVector: CGVector)`

~~~swift
let scroll = app.scrollViews.element
scroll.swipe(from: CGVector(dx: 0 dy: 0), to: CGVector(dx: 1, dy: 1))
~~~

Swipe is an alternative to `swipeUp`, `swipeDown`, `swipeLeft` and `swipeBottom` methods provided by XCTest. It lets you specify coordinates on the screen (relative to the view on which the method is called). In the snippet, swipe is performed from left top corner to bottom right.


##### `func swipe(to element: XCUIElement, avoidKeyboard: Bool)`

~~~swift
let scroll = app.scrollViews.element
let button = scroll.buttons.element
scroll.swipe(to:button)
~~~

This variation of swipe scrolls the screen until given element becomes visible. Note that XCTest automatically does the scrolling during `tap()`, but the method is still useful in some situations, for example to reveal element from behind keyboard.
