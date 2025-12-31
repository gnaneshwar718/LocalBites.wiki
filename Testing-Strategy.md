# Testing Strategy

This page describes the **testing structure, tools, and best practices** for LocalBites.

## Tools Used

- **Jest** – for unit testing JavaScript functions
- **Manual browser testing** – for UI validation

## Test File Structure example

```text
src/
└── js/
    ├── script.js
    ├── sum.js
    └── sum.test.mjs
Files ending with .test.js contain test cases.
```
Run tests using:
```
npm test
```