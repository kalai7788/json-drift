# JSON Drift

Compare two API responses by field. Find a missing key, a changed value or an unexpected addition without reading through formatting changes.

## Run locally

Download `index.html` and open it in a modern browser with an internet connection. React and ReactDOM load from jsDelivr. No build step or account is required.

## Try the fare example

The sample keeps Theni as the city, changes the fare from 40 to 45, removes the legacy flag and adds INR as the currency. Filter by `/fare` to isolate the price change, then export the filtered results as JSON.

## Comparison rules

- Object key order and whitespace are ignored. Arrays are compared by position, so inserting an item can produce multiple changes.
- Paths use JSON Pointer escaping. A key named `a/b` appears as `/a~1b`.
- The browser parses numbers using JavaScript precision. Quote large numeric IDs to preserve every digit.

Comparison runs in your browser. Use redacted examples and review the exported values before sharing.
