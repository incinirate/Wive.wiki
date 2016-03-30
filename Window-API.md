This API will be your main interface with the user as it is the basis of the concept of Wive. It allows for those fancy windows you get in Wive. It is relatively easy to use though!

---

# Functions

**Optional arguments will be wrapped with []**

For example if a declaration is *foo(nFoo,[sFoo])* then *nFoo* is required while *sFoo* is optional.

## window.new(sName,[nWidth],[nHeight])

Description:

* Use this function to instantiate a new window
* By default, windows are **not** visible. See [window:setVisible(bVis)](#setVisible)

Arguments:

* sName: The string that will be displayed in the top-left corner of the window
* nWidth: Initial width of the window in px
  - Defaults to 320px
* nHeight: Initial height of the window in px
  - Defaults to 180px

Returns:

1. An instance of window
  - Type: Table

Code Example:

    fooWin = window.new("My new window", 400, 300)

---

<a name="setVisible"></a>
## window:setVisible(bVis)

Description:

* Change the visibility of your window.
* By default, windows are **not** visible

Arguments:

* bVis: Boolean, false means the window will be invisible, true means it will be visible

Returns nothing

Code Example:

    fooWin = window.new("My window")
    fooWin:setVisible(true)

---

## window:setName(sName)

Description:

* Change the string displayed in the top left corner of the window

Arguments:

* sName: The string that will be displayed in the top-left corner of the window

Returns nothing

Code Example:

    fooWin = window.new("Old name")
    fooWin:setName("New name")

---

## window:getName()

Description:

* Returns the __*system*__ name for the window
  - An example return for a window named DebugWindow would be this: "`{WINDOW}-DebugWindow`"
* Used by the debug and error handling systems

No arguments

Returns:

1. The __*system*__ name for the window
  - Type: String

Code Example:

    fooWin = window.new("This Is My Name")
    log(fooWin:getName(),"DEBUG")

---

## window:focus()

Description:

* Brings the window to the top

No Arguments

Returns nothing

Code Example:

    fooWin = window.new("Unimportant Window")
    fooWin:focus()

---

## window:setDimensions(nWidth,nHeight)

Description:

* Re-sizes the window to the specified pixel values

Arguments:

* nWidth: New width of the window in px
* nHeight: New height of the window in px

Returns nothing

Code Example:

    fooWin = window.new("I'm A Window",200,100)
    fooWin:setDimensions(420,69)

---

## window:setResizable(bResizable)

Description:

* Sets whether the user can re-size the window by dragging the sides.
* A window by default is re-sizable

Arguments:

* bResizable: A boolean stating whether the user can re-size the window by dragging the sides

Returns nothing

Code Example:

    fooWin = window.new("MeIsWindow")
    fooWin:setResizable(false)

---

## window:setMinDimensions(nWidth,nHeight)

Description:

* Sets the minimum width and height of the window

Arguments:

* nWidth: The minimum width in px
* nHeight: The minimum height in px

Returns nothing

Code Example:

    fooWin = window.new("My Window")
    fooWin:setMinDimensions(320,180)

---

## window:setBackgroundColor(r,g,b)

Description:

* Sets the background color of the window contents

Arguments:

* r: The red value of the background (0-255)
* g: The green value of the background (0-255)
* b: The blue value of the background (0-255)

Returns nothing

Code Example:

    fooWin = window.new("My Colorful Window")
    fooWin.setBackgroundColor(255,0,0)

---

## window:getBackgroundColor()

Description:

* Returns the background color of the window contents in rgb

No Arguments

Returns:

1. r: The red value of the background (0-255)
  - Type: number
2. g: The green value of the background (0-255)
  - Type: number
3. b: The blue value of the background (0-255)
  - Type: number

Code Example:

    fooWin = window.new("My Colorful Window")
    log(table.concat({fooWin.getBackgroundColor()},","),"DEBUG")

---

## window:isVisible()

Description:

* Tells you whether the window is visible or not
* Used by the internal screen API to know whether or not to draw it

No arguments

Returns:

* Whether or not the window is visible
  - Type: Boolean

---

## window:draw()

Description:

* Use this function to have the window draw itself
* You shouldn't ever have to call this function, this is for the internal screen API so that it can draw the windows. It is automatically called by the screen API.

No Arguments

Returns nothing

Code example:

    fooWin = window.new("My window")
    fooWin:draw()

---