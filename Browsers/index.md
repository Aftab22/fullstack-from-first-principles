# How a browser turns HTML, CSS and JavaScript into a page

## 1. What is a browser?

A browser is an application that requests resources from web servers, interprets them and displays an interactive page. **HTML describes the content, CSS controls its presentation, and JavaScript can change both while the page is running.**

### What are its main components?

```mermaid
flowchart TD
  A[User interface] --> B[Browser controller]
  B --> C[Networking]
  C <-->|HTTPS| D[Web server]
  C -->|Response bytes| E[Rendering engine]
  E <-->|Scripts and DOM APIs| F[JavaScript engine]
  E --> G[Graphics and compositor]
  G --> H[Screen]
```

| Component | Responsibility |
|---|---|
| User interface | Address bar, tabs, Back and Reload |
| Browser controller | Coordinates navigation and chooses where to load the document |
| Networking and resource cache | Fetches HTML, CSS and JS or reuses available responses |
| Rendering engine | Parses HTML and CSS, manages the DOM, calculates styles and layout, prepares drawing instructions |
| JavaScript engine | Parses and executes JS, manages memory and garbage collection |
| Graphics and compositor | Rasterize drawing instructions into pixels and combine layers into a frame |

These are responsibilities. Browsers divide them across processes and threads differently.

### Which engines do browsers use?

| Desktop browser | Rendering engine | JavaScript engine |
|---|---|---|
| Chrome, Edge, Brave, Opera | Blink | V8 |
| Firefox | Gecko | SpiderMonkey |
| Safari | WebKit | JavaScriptCore |

**Chromium** is the open-source browser project that Chrome and Edge build on. **Blink** handles rendering. **V8** runs JavaScript. When V8 executes `document.querySelector("h1")`, it calls a DOM API supplied by the browser. The browser owns the document.

## 2. What happens when you enter a URL?

Suppose you enter `https://example.com/products` with an empty cache and no existing connection.

```mermaid
sequenceDiagram
  participant B as Browser
  participant D as DNS resolver
  participant S as Web server
  B->>D: Find the IP address for example.com
  D-->>B: IP address
  B->>S: Establish a secure connection
  B->>S: GET /products
  S-->>B: 200 OK and HTML bytes
  Note over B: Start parsing as bytes arrive
  par Stylesheet discovered
    B->>S: GET /site.css
    S-->>B: CSS bytes
  and Script discovered
    B->>S: GET /app.js
    S-->>B: JavaScript bytes
  end
```

1. **URL parsing** identifies the scheme (`https`), host (`example.com`) and path (`/products`).
2. **DNS** resolves the host to an IP address. The browser establishes a secure connection, typically TCP plus TLS for HTTP/2 or QUIC for HTTP/3.
3. **HTTP** returns a status, headers such as `Content-Type: text/html`, and a response body. The browser can start parsing before the last byte arrives.
4. **Resource discovery** starts more requests. External CSS and JS normally arrive in separate responses, often over the same connection. Their downloads can overlap.

## 3. What does the browser do with each file?

Follow this page through the rest of the notes.

**HTML · /products**
```html
<!doctype html>
<html lang="en">
<head>
  <title>Products</title>
  <link rel="stylesheet" href="/site.css">
  <script defer src="/app.js"></script>
</head>
<body>
  <h1>Products</h1>
  <button id="sale">Show sale</button>
</body>
</html>
```

**CSS · /site.css**
```css
body { color: navy }
h1 { font-size: 32px }
h1.sale { color: red }
```

**JavaScript · /app.js**
```js
const heading = document.querySelector("h1")
document.querySelector("#sale").addEventListener("click", () => {
  heading.classList.add("sale")
})
```

### HTML → DOM

The browser decodes bytes into characters. The tokenizer recognizes start tags, end tags and text. The tree builder uses those tokens and HTML parsing rules to create nodes in the **Document Object Model (DOM)**.

### CSS → CSSOM

The CSS parser turns selectors and declarations into structured rules exposed through the **CSS Object Model (CSSOM)**. The browser then matches rules to DOM elements to calculate their styles.

```mermaid
flowchart TD
  subgraph DOM
    A[html] --> B[head]
    A --> C[body]
    C --> D[h1]
    D --> E[Products]
    C --> F[button]
    F --> G[Show sale]
  end
  subgraph CSSOM
    H[Stylesheet] --> I["body { color: navy }"]
    H --> J["h1 { font-size: 32px }"]
    H --> K["h1.sale { color: red }"]
  end
  I -.->|Matches| C
  J -.->|Matches| D
  K -.->|Matches after click| D
```

The diagram omits the children of `head` for clarity.

- **Before the click**, the heading matches `h1`. It gets a 32px font size and inherits navy from `body`.
- **After the click**, JS changes the DOM class. The existing `h1.sale` rule now matches. Its red value applies directly to the heading, replacing the inherited color. **The stylesheet stays the same.**

### JavaScript → behavior

The browser downloads the script. Because it has `defer`, the browser finishes parsing HTML before executing it. The script registers a listener. The callback runs later when the user clicks.

## 4. What is the critical rendering path?

The **critical rendering path (CRP)** is the chain of work the browser must finish to display the initial page. The browser can paint a partial document while other resources are still loading.

```mermaid
flowchart TD
  A[HTML stream] --> B[HTML parser]
  B --> C[DOM built so far]
  B --> D[Discover and fetch CSS]
  D --> E[Parse CSS into CSSOM]
  C --> F[Calculate styles]
  E --> F
  F --> G[Render tree]
  G --> H[Layout]
  H --> I[Paint]
  I --> J[Rasterization]
  J --> K[Compositing]
  K --> L[Frame on screen]
```

| Stage | What happens in our example? |
|---|---|
| **Style calculation** | Match selectors, resolve competing declarations through the cascade, apply inheritance and compute the heading's styles. |
| **Render tree** | Create styled boxes for the heading and button. The title in `head` has no page box. |
| **Layout / reflow** | Calculate each box's dimensions and position using the viewport, text and surrounding boxes. |
| **Paint** | Record what to draw and in what order, including heading text and button background. |
| **Rasterization** | Turn drawing instructions into pixels, often in tiles. |
| **Compositing** | Arrange and combine layers into the frame shown on screen. |

**Is the render tree a copy of the DOM?** No. An element with `display: none` generates no box. With `visibility: hidden`, its box still occupies space. A CSS pseudo-element can generate a box without its own DOM node. “Render tree” is shorthand for several internal structures in modern engines.

**Why isn't JS a mandatory stage in the diagram?** HTML and CSS alone can produce a frame. JS joins the critical path when it delays parsing, creates essential content or occupies the main thread before paint.

## 5. Which files block page loading?

**Parser-blocking** means the HTML parser must wait. **Render-blocking** means the browser holds back rendering. A download can overlap parsing even if executing the downloaded code later interrupts it.

| In the HTML head | What happens? |
|---|---|
| `<link rel="stylesheet" href="site.css">` | A matching stylesheet normally blocks first render. HTML parsing usually continues. |
| `<script src="app.js"></script>` | The parser pauses until the classic script is ready and has executed. Earlier blocking CSS can delay execution. |
| `<script defer src="app.js"></script>` | Fetch during parsing. Execute after parsing, in document order, before DOMContentLoaded. |
| `<script async src="app.js"></script>` | Fetch during parsing. Execute as soon as ready, potentially interrupting parsing. Order is not guaranteed. |
| `<script type="module" src="app.js"></script>` | Fetch the module and its imports. Deferred by default. |

### Interview scenario · Can CSS delay JavaScript?

Remove `defer` from our example. Suppose both downloads start at 0 ms.

```mermaid
sequenceDiagram
  participant P as HTML parser
  participant C as Stylesheet
  participant J as Classic script
  P->>C: Request CSS
  P->>J: Request JS and pause parsing
  Note over J: 80 ms — JS downloaded
  C-->>J: 300 ms — CSS ready
  Note over J: Execute for 20 ms
  J-->>P: 320 ms — resume parsing
  Note over P: Now build the heading and button
```

The script could read computed styles, so it waits for the earlier stylesheet. The parser reaches the body after roughly **max(300, 80) + 20 = 320 ms**. A preload scanner may discover later files during that pause, but it does not build the DOM.

**There's also a bug.** Without `defer`, both queries run before the body exists. They return `null`, so registering the listener throws. Restoring `defer` fixes the timing. It still cannot guarantee an earlier paint because script execution also uses the main thread.

## 6. How does JavaScript actually run?

A typical engine parses JS into a syntax tree, generates bytecode and executes it. A just-in-time compiler may optimize frequently executed code into machine code.

- **Call stack** tracks active functions. Synchronous code runs to completion before another task runs on the same thread.
- **Heap** stores objects and functions. Garbage collection reclaims unreachable memory.
- **Event loop** coordinates tasks such as clicks and timers with microtasks such as promise callbacks and opportunities to render.

```mermaid
flowchart LR
  A[Click task] --> B[Run listener]
  B --> C[Change DOM class]
  C --> D[Drain microtasks]
  D --> E{Time to render?}
  E -->|Yes| F[Update styles and paint]
  E -->|No| G[Continue event loop]
  F --> G
```

**Why doesn't a DOM change appear immediately?** JS changes the class synchronously. The browser still needs a rendering opportunity. A long function or endless chain of microtasks can delay the next frame.

**What if JS is disabled?** The heading and button still render with CSS. The listener never registers, so clicking the button does not turn the heading red. A page whose entire DOM depends on JS might show only an empty shell.

## 7. How do you diagnose browser performance?

| Symptom | What to check | Likely improvement |
|---|---|---|
| Slow first response | Network waterfall and time to first byte (TTFB) | Reduce redirects and server wait |
| Blank page despite HTML arriving | Blocking CSS and synchronous scripts | Reduce critical CSS and defer nonessential JS |
| Main content appears late | Largest Contentful Paint (LCP) element and its request start | Make important content discoverable in initial HTML |
| A click feels slow | Interaction to Next Paint (INP), long tasks and layout work | Split heavy JS and batch DOM reads before writes |
| Content jumps | Cumulative Layout Shift (CLS) and shifting elements | Reserve space before content loads |

**Good Core Web Vitals at the 75th percentile** — LCP ≤ 2.5 seconds, INP ≤ 200 ms, CLS ≤ 0.1.

### Which rendering stages repeat after a change?

- **Change heading color** → style calculation, paint and composition. Geometry stays the same.
- **Change heading font size** → usually layout as well, since the text can wrap and move the button.
- **Animate transform or opacity** → may need only compositing when the browser can reuse an existing layer.

**What is forced reflow?** After changing a width, reading `offsetWidth` can force the browser to calculate layout immediately. Repeating that write/read pattern in a loop causes layout thrashing. Read required dimensions together, then apply the writes.

## Quick interview recap

**Can the page paint before all files finish?** Yes. The browser needs enough DOM and the relevant blocking styles for that frame.

**Does DOMContentLoaded mean the page is visible?** No. It signals that HTML parsing and normal deferred script processing have finished. First paint is a separate milestone. The window `load` event also waits for dependent resources such as ordinary images.

**Where would you look first?** Use DevTools Network to see when files were requested and received. Use Performance to see when JS ran and when the browser calculated styles, performed layout and painted.
