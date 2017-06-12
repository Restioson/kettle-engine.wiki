If you're a kind soul and wish to contribute to Kettle, please read through this document.

## Style

- No [Hungarian Notation](https://en.wikipedia.org/wiki/Hungarian_notation)
- No `m_` member prefixes
- Always, when possible, use `this`
- Keep the open braces on the same line. E.g:
```kotlin
if (condition) {
    /* ... */
}
```
- Don't put other keywords stuff on end brace lines. E.g:
```kotlin
// Don't do this
try {
    /* ... */
} catch (e: Exception) {
   /* ... */
}

// Do this
try {
   /* ... */
}

catch (e: Exception) {
   /* ... */
}
```
- Use whitespace!
- If necessary, break stuff up into different lines
- Keep style consistent

## General
- Please, *please*, don't break Gradle
- Use pooling where possible
- Make APIs simple and clear
- Avoid unnecessary and temporary allocations
- Use interfaces to generalise if needed
- Use American English in code. This does not apply in comments