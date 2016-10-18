### &lt;type &gt;text&lt;/type&gt;

Animate the typing of a string into the given `window` or main page.

Attributes

* **window (optional)** - Specify which window to type in, or null for the main page.

```jsx
const { type } = require("demokit/keyboard");

<click selector = "input[type=text]"/>
<type>Hello There!</type>
```

---

### &lt;br /&gt;

Use `<br/>` for newlines when typing.

```jsx
const { type, br } = require("demokit/keyboard");

<type>
    Hello There!<br/>
    How are you?
</type>
```

---

### &lt;paste &gt;text&lt;/type&gt;

Immediately inserts text, as if it had been pasted by the user.

Attributes

* **window (optional)** - Specify which window to paste in, or null for the main page.

```jsx
const { type, paste } = require("demokit/keyboard");

<type>var URL = "<paste>http://github.com/runkitdev/demokit</paste>"</type>
```

---

### &lt;key /&gt;

Types a single character code. Available character codes can be found [here](https://github.com/electron/electron/blob/master/docs/api/accelerator.md).

```jsx
const { key } = require("demokit/keyboard");

<key code = "escape"/>
```