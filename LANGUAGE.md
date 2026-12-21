# Veyra language reference for humans and code generators

This guide targets Veyra 0.2.0. Use only the constructs listed here. See [README](README.md) for installation, builds, packaging and Windows integration.

## Generate a runnable program

1. Save UTF-8 text in main.veyra. Use four spaces per block level. Write one statement per line.
2. Use exact capitalization. Import built-ins with get before calling them. Console is always present.
3. Create and change variables with set. Bare assignments configure previously declared UI controls. Use one equals sign for equality inside expressions.
4. Use double quotes, // comments and ${name} interpolation. Use a colon only after window.create, ui.add and event headers. Never emit end, braces for blocks, semicolons, ==, single-quoted strings or JavaScript inside Veyra.
5. Inside `ui.add:`, indent the window selector, component declarations and initial settings equally. Use unique identifiers. Dedent before `on` handlers. Replace `<cornerradius>` with an integer like 8.
6. Run `veyra check main.veyra` to parse without executing and `veyra run main.veyra` to exercise behavior. Treat runtime failures separately from parse errors. Relative paths resolve from the script folder.
7. For web projects return each file separately. Keep HTML, CSS and JavaScript in the same project with relative asset paths. Provide a native solution unless the user wants web technology.

### Complete console program

```veyra
get OS
set username = "Tonuxy"
set age = 15
set running = true
set price = 3.75
set result = null
if age = 15
    console.log("Welcome, ${username}!", age)
else if age > 15
    console.warn("Older")
else
    console.error("Younger")
loop 3
    console.log("Cost", price * 2)
    os.sleep(100)
delete result
```

## Lexical rules and grammar

Identifiers match `[A-Za-z_][A-Za-z0-9_]*`. Names are case-sensitive. Avoid keywords, true, false, null, center, middle, event and module prefixes as variable names. An optional UTF-8 BOM is accepted. Blank lines and // comments do not affect indentation. A tab counts as four spaces. Top-level statements start at column one. Siblings align at the same indentation. Each block needs at least one statement. A dedent must return to an existing level.

Below, square brackets indicate an optional part, braces indicate repetition, and BLOCK starts on the next line with increased indentation. Quotes in this grammar mark tokens.

```text
program     = { statement }
statement   = "get" name | "delete" name | "set" name "=" expression
            | "if" expression BLOCK { "else if" expression BLOCK } [ "else" BLOCK ]
            | "loop" ( "forever" | expression ) BLOCK
            | "break" | "stop" | "forcestop" | call
            | "window.create:" PROPERTIES | "ui.add:" UI_BLOCK
            | "on" name "." name ":" BLOCK
PROPERTIES  = indented lines of name "=" expression
UI_BLOCK    = "window" "=" expression [ "container" "=" expression ] { controlLine }
controlLine = "ui." component "=" name | name "=" arguments
update      = name "=" arguments   // allowed in an event handler, including its conditions and loops
arguments   = expression { "," expression }
call        = name "." name "(" [ arguments ] ")"
expression  = sum { comparison sum }
comparison  = "=" | "!=" | "<" | ">" | "<=" | ">="
sum         = product { ( "+" | "-" ) product }
product     = unary { ( "*" | "/" | "%" ) unary }
unary       = "-" unary | atom
atom        = literal | name | call | "(" expression ")"
```

The parser limits a line to 128 tokens, blocks to 48 nested levels and recursive expression parsing to 64 levels. There are no user-defined functions, classes, arrays, dictionaries, logical and/or operators, exception handlers, imports from arbitrary source files or asynchronous language primitives in this release. Use nested conditions and named intermediate variables.

## Values and expressions

| Kind | Examples | Behavior |
|---|---|---|
| Integer | `0`, `-12`, `42` | Signed 64-bit arithmetic with overflow errors. Positive literal magnitude up to 9223372036854775807. |
| Decimal | `0.5`, `12.00` | Double precision. Write digits on both sides of the dot. |
| Boolean | `true`, `false` | Comparisons return booleans. |
| String | `"text"` | UTF-8, double quoted. Escapes include `\n`, `\r`, `\t`, `\"` and `\\`. |
| Null | `null` | Missing value. Distinct from zero, false and empty text. |
| Color | `#000000` | Six hexadecimal digits after a hash. Evaluates as a string. |

All variables share a single script scope, including event handlers. Repeating set updates or changes the type of a variable. Deleting or reading an undefined variable is an error. Strings interpolate existing variable names with `${name}`. Interpolation does not evaluate expressions. To print a literal interpolation marker, concatenate `"$" + "{name}"`. A plus with either operand a string converts both to text and concatenates. Otherwise arithmetic requires numbers. Division returns a decimal. Remainder uses %. Zero divisors fail. Parentheses override precedence. Equal-precedence operators associate to the left. Compare two values at a time. Mixed decimal and integer comparisons use double precision, which can round large integers.

Ordering works on numeric pairs and on string pairs in byte order. Different nonnumeric types compare unequal. Conditions treat false, zero, null and empty strings as false. Other values are true.

```veyra
set n = 0
loop forever
    set n = n + 1
    if n >= 5
        break
    console.log("n = " + n)
```

A fixed loop evaluates its count once and requires a nonnegative integer. Break exits the innermost loop. Stop ends the script and flushes standard output. Forcestop unwinds execution immediately, skipping further script statements. Both release owned resources. Ctrl+C and Ctrl+Break request cancellation at interpreter polling points. A blocking system call can delay cancellation. Closing the final window ends execution. Normal completion and script stops return status 0. Errors return 1, usually with `line N`.

## Library

Imports are idempotent and take effect when executed. Calls evaluate arguments from left to right. Commands without a result return null.

| Import | Call | Result or effect |
|---|---|---|
| Always | `console.log(a, b)` | Space-separated values to stdout, followed by newline. Zero or more arguments. |
| Always | `console.warn(...)`, `console.error(...)` | Labeled stderr messages, yellow or red in a Windows console. Both continue execution. |
| Always | `console.clear()` | Clear the attached console. |
| `get OS` | `os.cwd()` | Current script directory as text. |
| `get OS` | `os.env("NAME")` | Environment text or null for missing or empty values. |
| `get OS` | `os.sleep(250)` | Wait an integer number of milliseconds from 0 to 2147483647 while pumping messages. |
| `get Files` | `files.exists("notes.txt")` | Boolean for a file or directory. |
| `get Files` | `files.read("notes.txt")` | File contents as a string. Use UTF-8 for display. |
| `get Files` | `files.write("notes.txt", text)` | Create or replace a file with the text representation of a value. Create parent folders beforehand. |
| `get Network` | `network.get("https://example.com/")` | Synchronous HTTPS GET. Returns the response body as a string, up to 16 MiB. Non-2xx responses and transport failures raise errors. |
| `get UI` | `ui.value("name")` | Read a control by its quoted identifier. |
| `get Window` | `web.send("reply")` | Post a string to the ready WebView2 entry page. |

Paths can use forward slashes. Backslashes in string literals must be doubled. File operations can access paths outside the project. Scripts have the current user's permissions. Never pass unchecked network or browser data to file operations.

## Native desktop apps

**Breaking change in 0.2.0.** Move each control declaration and its initial settings inside the corresponding `ui.add:` block. Write one line per entry. Start with `window`, followed by optional `container`. Indent every entry to the same level. Declare each control before assigning it in that block. Reserve the names `window` and `container` for selectors.

Keep variable setup outside the block. Dedent to end the layout and register an event handler. Inside a handler you can update an existing control by name, including inside an `if` or `loop`. A new declaration always requires a `ui.add:` block.

```veyra
get UI
get Window
window.create:
    title = "Test"
    width = 700
    height = 700
    resizable = false
ui.add:
    window = "Test"
    ui.text = heading
    heading = "Ask Lantern anything.", center
    ui.list = list
    list = "First item", "Second item"
```

List values are items. To place the heading above the list, declare the heading first. Use double quotes around literal text.

```veyra
get Window
get UI
window.create:
    title = "Welcome"
    width = 620
    height = 480
    resizable = true
ui.add:
    window = "Welcome"
    ui.text = heading
    heading = "Who are you?", center
    ui.input = person
    person = "Olive"
    ui.button = start
    start = #172C45, "Get Started", 10
on start.click:
    set name = ui.value("person")
    heading = "Welcome to Veyra, ${name}!", center
    console.log("Button clicked!")
```

Window properties are title (default Veyra), width (800), height (600), resizable (true) and optional html. Dimensions are outer pixels. Width range is 120–16384, height 100–16384. Use unique titles. The newest window is selected automatically. Use ui.add to switch back to another window. Native controls stack vertically in declaration order, with 20-pixel side margins. A middle-aligned label starts at the vertical center if there is room. Controls below it continue downward. There is no automatic page scrolling. Size the window for its contents.

For each row, put both lines inside `ui.add:`, aligned with `window`. An event handler can repeat the second line to update the control.

| Declaration and configuration | Readback and event |
|---|---|
| `ui.button = go`<br>`go = #000000, "Start", 8` | Caption, `go.click`. Radius 0–100 pixels. Caption alone uses defaults. |
| `ui.text = title`<br>`title = "Welcome", center, middle` | Caption. Omit middle or both alignment options for normal flow. |
| `ui.input = query`<br>`query = "Initial"` | Single-line text, `query.change`. |
| `ui.checkbox = agree`<br>`agree = "Enable", true` | Checked boolean, `agree.click`. |
| `ui.slider = volume`<br>`volume = 40` | Integer 0–100, `volume.change`. |
| `ui.progress = meter`<br>`meter = 75` | Integer 0–100. |
| `ui.list = cities`<br>`cities = "Oslo", "Paris"` | Selected string or null, `cities.change`. |
| `ui.dropdown = color`<br>`color = "Red", "Blue"` | Selected text, `color.change`. |
| `ui.image = logo`<br>`logo = "assets/logo.bmp"` | Native BMP display. Use a bitmap sized for the available space. |
| `ui.container = options`<br>`options = "Options"` | Group box caption. Select it with ui.add. |

```veyra
get Window
get UI
window.create:
    title = "Settings"
ui.add:
    window = "Settings"
    ui.container = options
    options = "Volume"
ui.add:
    window = "Settings"
    container = "options"
    ui.slider = volume
    volume = 30
ui.add:
    window = "Settings"
    ui.progress = meter
    meter = 30
on volume.change:
    meter = event
```

Select the same window without container to return to the outer layout. Nested containers are unsupported. All control identifiers are global to the script. List and dropdown assignments replace all options and select the first item.

Handlers register when execution reaches on. A subsequent registration for the same event replaces it. The global variable event holds the latest event value, matching the control readback at notification time. Programmatic changes may fire change notifications. Avoid setting an input from its own change handler. Events are queued and processed serially between statements or in the window message loop. Keep handlers short. A running handler prevents further handlers from executing until it returns. A window keeps the program alive after the last statement. No manual forever loop is needed.

## WebView2 applications

Use one HTML window per process. Start with [the web example](examples/web). Keep a simple ASCII entry filename containing letters, digits, dot, underscore or hyphen. The HTML directory is mounted at `https://veyra.invalid/`. Keep private files out of that directory. Use only trusted scripts and dependencies. Entry-page JavaScript can invoke any action your Veyra handler permits.

```veyra
get Window
window.create:
    title = "Browser example"
    html = "index.html"
on web.message:
    if event = "getGreeting"
        web.send("Welcome from Veyra")
```

Save the following as index.html alongside main.veyra.

```html
<!doctype html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css">
<p id="message">Waiting</p>
<script src="script.js"></script>
```

In style.css use `body { font: 20px system-ui; padding: 2rem }`. In script.js use

```js
chrome.webview.addEventListener("message", e => {
  document.getElementById("message").textContent = e.data;
});
chrome.webview.postMessage("getGreeting");
```

The bridge accepts strings from the exact entry-page URL, up to 65,536 UTF-16 code units. Other top-level navigation and popups are blocked. The page sends first so the WebView is ready before web.send. Use explicit allowlisted request names and return only intended data. There is no automatic execution of incoming Veyra source or exposure of all built-ins.

## Troubleshooting

* **Unexpected indentation** usually means a statement is indented without a block header, or a dedent missed a previous level.
* **Expected indented block** means the header has no body. A comment alone is empty.
* **Unknown control** often means a variable update omitted set or a handler used an identifier before declaration.
* **Missing get** means execution reached a module call before its import.
* **WebView2 failed** warrants checking the Evergreen installation, HTML filename and asset paths. Check the browser console for JavaScript errors.
* **No output after double-click** can mean the program has already completed. Run from a terminal to see errors and output.


