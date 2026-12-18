# 📝 Study Room with Task Editing (나만의 디지털 공부방 수정 기능)

This React version of Study Room adds inline editing and a timer reset to the subject-based homework list.

[Open the standalone Study Room demo](https://k-hto.netlify.app/) · [View this version on Netlify](https://k-ht.netlify.app/)

This deployment serves the JSX source as text. The screenshot below uses the local React preview described under **Run locally**.

<img src="docs/screenshots/app.png" width="860" alt="The Korean assignment is open for editing while the timer runs and one of four tasks is complete.">

*The Korean assignment is open for editing while the timer runs and one of four tasks is complete.*

## ✨ Features

* Group assignments by subject and track the completed fraction in an SVG ring.
* Edit a task in place and save its new title without losing its completed state.
* Reset a running countdown to the selected number of minutes.

## 🛠️ Built With

React hooks, JSX, SVG and Tailwind CSS.

## How it works

An editing ID identifies the open row, while a separate draft holds the text being typed. Saving replaces only the matching task’s text. The ID, subject and checkbox state stay intact.

## Try it

Add two tasks. Select **수정** (Edit) beside one, change the title and select **저장** (Save). Start the clock and press **리셋** (Reset) to return to the chosen duration.

The [standalone version](https://github.com/numd-maker/ktodo) runs directly as HTML.

## Run locally

The source file is a React component. To run it in a React project that has Tailwind CSS enabled, copy the contents of [index.html](index.html) into `src/App.jsx` and import the default `App` component from your entry point.

For the browser preview shown above, save this code as `preview.py` next to `index.html` and run `python preview.py` with Python 3. The script adapts the module imports for a browser and leaves the original source intact.

```python
from pathlib import Path

source = Path("index.html").read_text(encoding="utf-8")
source = source.replace("import React, { useState, useEffect } from 'react';",
                        "const { useState, useEffect } = React;")
source = source.replace("export default function App()", "function App()")
page = '''<!doctype html>
<html lang="ko">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Study Room</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.28.5/babel.min.js"></script>
<div id="root"></div>
<script type="text/babel">
''' + source + '''
ReactDOM.createRoot(document.getElementById("root")).render(<App />);
</script>
</html>'''
Path("preview.html").write_text(page, encoding="utf-8")
```

Open `preview.html` in a browser with internet access.
