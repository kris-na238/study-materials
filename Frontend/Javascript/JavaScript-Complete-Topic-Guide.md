# JavaScript Interview — Complete Topic Guide

> Every major JavaScript interview topic with an interview-friendly explanation, code, and a scenario-based example. Topics are ordered so each one builds on the ones before it: values → scope → functions → closures → `this` → objects → prototypes → async → browser → implement-it rounds.
>

**How each subtopic is laid out**

- **Explanation**: what to say in the interview
- **Code**: the smallest example that proves you understand it
- **Scenario**: a "what would you do if…" question and the answer
- **Tip / Follow-up**: what interviewers dig into next
- **Interview Questions**: every section ends with 5–7 frequently asked questions and answers (⭐ = asked very often)
- **Interview priority**: every section and subsection is rated by how often it comes up in interviews: ⭐⭐⭐ very often (must know), ⭐⭐ often, ⭐ low priority (know the one-liner)

---

## Table of Contents

**[The Big Picture](#the-big-picture)**: how all the topics connect

**Part A: The Language Core**

1. [Data Types & Values](#1-data-types--values) ⭐⭐⭐
2. [Variables, Scope & Hoisting](#2-variables-scope--hoisting) ⭐⭐⭐
3. [Type Coercion & Equality](#3-type-coercion--equality) ⭐⭐⭐
4. [Functions](#4-functions) ⭐⭐⭐
5. [Closures](#5-closures) ⭐⭐⭐
6. [The `this` Keyword, call, apply & bind](#6-the-this-keyword-call-apply--bind) ⭐⭐⭐

**Part B: Objects & Data Structures**

7. [Objects in Depth](#7-objects-in-depth) ⭐⭐⭐
8. [Prototypes & Inheritance](#8-prototypes--inheritance) ⭐⭐⭐
9. [Classes](#9-classes) ⭐⭐
10. [Arrays & Array Methods](#10-arrays--array-methods) ⭐⭐⭐
11. [Modern Syntax (ES6 to ES2025)](#11-modern-syntax-es6-to-es2025) ⭐⭐⭐
12. [Map, Set, WeakMap & WeakSet](#12-map-set-weakmap--weakset) ⭐⭐
13. [Iterators & Generators](#13-iterators--generators) ⭐

**Part C: Asynchronous JavaScript**

14. [The Event Loop](#14-the-event-loop) ⭐⭐⭐
15. [Callbacks & Promises](#15-callbacks--promises) ⭐⭐⭐
16. [Async/Await](#16-asyncawait) ⭐⭐⭐
17. [Error Handling](#17-error-handling) ⭐⭐

**Part D: JavaScript in the Real World**

18. [Modules](#18-modules) ⭐⭐
19. [DOM & Events](#19-dom--events) ⭐⭐⭐
20. [Browser APIs, Storage & Networking](#20-browser-apis-storage--networking) ⭐⭐
21. [Memory Management & Garbage Collection](#21-memory-management--garbage-collection) ⭐⭐
22. [Design Patterns in JavaScript](#22-design-patterns-in-javascript) ⭐
23. [Security Basics](#23-security-basics) ⭐

**Part E: Interview Rounds**

24. [Functional Patterns: Currying, Compose, Debounce & Throttle](#24-functional-patterns-currying-compose-debounce--throttle) ⭐⭐⭐
25. [Polyfills & Implement-It Questions](#25-polyfills--implement-it-questions) ⭐⭐⭐
26. [Output-Based (Predict the Output) Questions](#26-output-based-predict-the-output-questions) ⭐⭐⭐

**[Revision Cheat Sheet](#revision-cheat-sheet)**: one line per topic

**[Commonly Confused Pairs](#commonly-confused-pairs)**: interview traps side by side

---

## The Big Picture

JavaScript interviews test **one mental model: how the engine stores values, finds variables, runs functions and schedules work.** Every topic in this guide is a layer of that model.

```
 ┌─ INTERVIEW ROUNDS ───────────────────────────────────────────────────────────┐
 │  Debounce/throttle/currying (24) · Polyfills (25) · Predict the output (26)  │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ REAL WORLD ─────────────────────────────────────────────────────────────────┐
 │  Modules (18) · DOM & events (19) · Browser APIs (20) · Memory (21)          │
 │  Patterns (22) · Security (23)                                               │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ ASYNC ──────────────────────────────────────────────────────────────────────┐
 │  Event loop (14) ──► Promises (15) ──► async/await (16) ──► Errors (17)      │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ OBJECTS ────────────────────────────────────────────────────────────────────┐
 │  Objects (7) ──► Prototypes (8) ──► Classes (9)                              │
 │  Arrays (10) · Modern syntax (11) · Map/Set (12) · Iterators (13)            │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ CORE ───────────────────────────────────────────────────────────────────────┐
 │  Types (1) ──► Scope & hoisting (2) ──► Coercion (3) ──► Functions (4)       │
 │           ──► Closures (5) ──► this (6)                                      │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**The one idea behind JavaScript:** *a single thread runs one function at a time; each function remembers the scope it was created in; objects share behaviour through a prototype chain; slow work is handed off and comes back through queues.*

```
 code ──► parse ──► creation phase (hoisting) ──► execution (call stack)
                                                        │
             Web APIs (timers, fetch, DOM events) ◄─────┘
                         │
                         ▼
        microtask queue (promises)  ──► run ALL, then
        macrotask queue (timers, I/O) ──► run ONE ──► render ──► repeat
```

**Threads that connect the topics**

1. **The scope thread.** `var`/`let`/`const` ([2.1](#21-var-vs-let-vs-const)) → hoisting and the TDZ ([2.3](#23-hoisting--the-temporal-dead-zone)) → lexical scope ([2.2](#22-scope-global-function-block--the-scope-chain)) → closures ([5.1](#51-what-is-a-closure)) → the loop-with-`setTimeout` bug ([5.3](#53-closures-in-loops-the-classic-bug)).
2. **The `this` thread.** Call-site rules ([6.1](#61-the-four-binding-rules)) → arrow functions ([6.2](#62-arrow-functions--lexical-this)) → `bind` polyfill ([6.3](#63-call-apply--bind)) → `new` ([8.3](#83-what-new-actually-does)) → classes ([9.1](#91-class-syntax-is-sugar-over-prototypes)).
3. **The reference thread.** Primitive vs reference ([1.2](#12-primitives-vs-references)) → equality ([3.1](#31-double-equals-vs-triple-equals-vs-objectis)) → copying ([7.3](#73-shallow-vs-deep-copy)) → immutable array methods ([10.3](#103-mutating-vs-non-mutating-methods)) → memory leaks ([21.2](#212-common-memory-leaks)).
4. **The async thread.** Event loop ([14.1](#141-call-stack-web-apis--queues)) → microtasks vs macrotasks ([14.2](#142-microtasks-vs-macrotasks)) → promises ([15.2](#152-promise-states--chaining)) → combinators ([15.3](#153-promiseall-allsettled-race--any)) → async/await ([16.1](#161-how-asyncawait-works)) → output questions ([26](#26-output-based-predict-the-output-questions)).
5. **The implement-it thread.** Closures ([5](#5-closures)) + `this` ([6](#6-the-this-keyword-call-apply--bind)) + promises ([15](#15-callbacks--promises)) → debounce/throttle ([24.3](#243-debounce)) → polyfills ([25](#25-polyfills--implement-it-questions)).

---

## 1. Data Types & Values

**Interview priority:** ⭐⭐⭐

### 1.1 The Eight Data Types

**Interview priority:** ⭐⭐⭐

**Explanation**
JavaScript is **dynamically typed**: variables don't have types, values do. There are **8 types**:

- **7 primitives**: `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`
- **1 non-primitive**: `object` (arrays, functions, dates, maps and regexes are all objects)

Primitives are **immutable**: string methods return a new string, they never change the original.

```js
typeof 'hi'          // 'string'
typeof 42            // 'number'
typeof 10n           // 'bigint'
typeof true          // 'boolean'
typeof undefined     // 'undefined'
typeof Symbol('id')  // 'symbol'
typeof {}            // 'object'
typeof []            // 'object'   ← use Array.isArray([])
typeof null          // 'object'   ← historical bug, kept for compatibility
typeof function(){}  // 'function' ← functions are objects, but typeof special-cases them
typeof NaN           // 'number'   ← "Not a Number" is a number
```

**Scenario:** *"How do you reliably check if a value is an array, a plain object, or null?"*

```js
Array.isArray(value);                                   // array
value === null;                                         // null
Object.prototype.toString.call(value);                  // '[object Date]', '[object Object]'...
typeof value === 'object' && value !== null && !Array.isArray(value); // plain-ish object
```

**Tip:** Interviewers love `typeof null`. Say: "it returns `'object'` because of a bug in the first implementation, where null was the zero pointer and objects had type tag 0. Fixing it would break the web."

---

### 1.2 Primitives vs References

**Interview priority:** ⭐⭐⭐

**Explanation**

- **Primitives** are copied **by value**. Assigning one to a new variable copies the value.
- **Objects** are handled **by reference**. Assigning copies the *reference*, so both variables point at the same object.
- JavaScript is always **pass-by-value**. For objects the value being passed is the reference ("call by sharing"). That's why you can mutate a passed object but not reassign the caller's variable.

```js
let a = 10;
let b = a;   b = 20;
console.log(a); // 10 (copy)

const o1 = { n: 1 };
const o2 = o1;  o2.n = 2;
console.log(o1.n); // 2 (same object)

function mutate(obj)   { obj.n = 99; }        // changes caller's object
function reassign(obj) { obj = { n: 100 }; }  // only changes the local variable
const x = { n: 1 };
mutate(x);   // x.n === 99
reassign(x); // x.n still 99
```

**Scenario:** *"A function receives a config object, changes a field, and a bug shows up elsewhere in the app."* The function mutated a shared reference. Copy first (`{ ...config, field: v }`) or freeze shared config objects in development.

**Tip:** `{} === {}` is `false` because two separate objects have two separate references. This is the root of React's "new object every render" issues.

---

### 1.3 `null` vs `undefined`, NaN & Special Numbers

**Interview priority:** ⭐⭐

**Explanation**

- `undefined`: a value was **never assigned** (missing variable value, missing property, missing argument, no `return`).
- `null`: **intentionally empty**, set by the programmer.
- `NaN` is the only value **not equal to itself**. Use `Number.isNaN()`. The global `isNaN()` coerces first, so `isNaN('abc')` is `true`.
- All numbers are 64-bit floats (IEEE 754), so `0.1 + 0.2 !== 0.3`. Integers are only exact up to `Number.MAX_SAFE_INTEGER` (2^53 − 1); beyond that, use `BigInt`.

```js
let u;                 // undefined
const n = null;        // deliberate "no value"
null == undefined      // true
null === undefined     // false

NaN === NaN            // false
Number.isNaN(NaN)      // true
isNaN('abc')           // true  (coerces 'abc' → NaN)
Number.isNaN('abc')    // false (no coercion)

0.1 + 0.2              // 0.30000000000000004
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON // true: compare floats with a tolerance

2 ** 53 + 1            // 9007199254740992 (precision lost)
2n ** 53n + 1n         // 9007199254740993n
```

**Scenario:** *"Prices in a cart total show 19.999999999."* Store money as integer cents (or use a decimal library) and format on display with `Intl.NumberFormat`.

**Tip:** `-0` exists: `0 === -0` is `true`, but `Object.is(0, -0)` is `false`.

---

### 1.4 Interview Questions

**Q1. How many data types does JavaScript have?** ⭐
Eight: seven primitives (string, number, bigint, boolean, undefined, null, symbol) and object. Arrays, functions and dates are all objects. Primitives are immutable and compared by value; objects are compared by reference.

**Q2. Why does `typeof null` return `'object'`?** ⭐
It's a bug from the first version of JavaScript. Values were stored with a type tag, objects had tag 0, and `null` was the null pointer, which also read as 0. Changing it would break existing websites, so it stays. Check `value === null` instead.

**Q3. What's the difference between `null` and `undefined`?** ⭐
`undefined` means a value was never assigned: an uninitialised variable, a missing property or argument, or a function with no return. `null` is an explicit "no value" set by the programmer. They are loosely equal (`null == undefined`) but not strictly equal. `typeof undefined` is `'undefined'` and `typeof null` is `'object'`.

**Q4. Is JavaScript pass-by-value or pass-by-reference?**
Always pass-by-value. For objects the value is a reference, so a function can mutate the caller's object but can't make the caller's variable point to a different object. This is sometimes called "call by sharing".

**Q5. Why is `0.1 + 0.2 !== 0.3`?** ⭐
Numbers are IEEE 754 binary floats, and 0.1 and 0.2 can't be represented exactly in binary, so a tiny rounding error appears. Compare with a tolerance (`Number.EPSILON`), round for display, or use integer cents for money.

**Q6. How do you check for NaN?**
`Number.isNaN(x)` or `Object.is(x, NaN)`. `x === NaN` is always false because NaN isn't equal to itself. Avoid the global `isNaN`, which converts its argument to a number first, so `isNaN('hello')` is `true`.

**Q7. When would you use BigInt?**
When integers go beyond 2^53 − 1, for example 64-bit IDs from a database or exact large-number arithmetic. You can't mix BigInt and Number in arithmetic without converting, and `JSON.stringify` throws on BigInt, so IDs are usually sent as strings.

---

## 2. Variables, Scope & Hoisting

**Interview priority:** ⭐⭐⭐

### 2.1 `var` vs `let` vs `const`

**Interview priority:** ⭐⭐⭐

**Explanation**

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Hoisted | Yes, initialised to `undefined` | Yes, but uninitialised (TDZ) | Yes, but uninitialised (TDZ) |
| Re-declare in same scope | Allowed | Error | Error |
| Re-assign | Allowed | Allowed | Error |
| Creates property on `window` (global) | Yes | No | No |

`const` stops **reassignment**, not **mutation**: a `const` object's properties can still change.

```js
function demo() {
  if (true) {
    var a = 1;
    let b = 2;
  }
  console.log(a); // 1  (function-scoped)
  console.log(b); // ReferenceError (block-scoped)
}

const user = { name: 'Ana' };
user.name = 'Bo';     // ✅ mutation allowed
user = {};            // ❌ TypeError: Assignment to constant variable
```

**Scenario:** *"Which should a team default to?"* `const` by default, `let` when the variable is reassigned, never `var`. It makes intent clear and avoids function-scope surprises.

**Tip:** To make an object truly read-only, use `Object.freeze` (shallow), see [7.4](#74-property-descriptors-freeze-seal--preventextensions).

---

### 2.2 Scope: Global, Function, Block & the Scope Chain

**Interview priority:** ⭐⭐⭐

**Explanation**
**Scope** decides where a variable is visible. JavaScript uses **lexical (static) scope**: what a function can see is decided by **where it is written**, not where it is called.

When a variable is used, the engine looks in the current scope, then the outer one, and so on up to global. This is the **scope chain**. If it isn't found anywhere, you get a `ReferenceError`.

```js
const color = 'red';             // global scope

function outer() {
  const size = 'L';              // function scope
  function inner() {
    const qty = 2;               // inner function scope
    console.log(color, size, qty); // walks up the chain: inner → outer → global
  }
  inner();
}

// Lexical, not dynamic:
const x = 'global';
function show() { console.log(x); }
function run() { const x = 'local'; show(); }
run(); // 'global' (show was written in global scope)
```

**Scenario:** *"Two scripts on a page both declare `var config` and break each other."* Top-level `var` in classic scripts is a global and a `window` property. Use ES modules (each module has its own scope) or wrap code in an IIFE.

**Tip:** Variable **shadowing** (an inner variable with the same name as an outer one) is legal but makes code harder to read; linters can flag it.

---

### 2.3 Hoisting & the Temporal Dead Zone

**Interview priority:** ⭐⭐⭐

**Explanation**
Before running code, the engine does a **creation phase** in which it registers all declarations in each scope. This is **hoisting**:

- **Function declarations** are hoisted **with their body**, so you can call them before the line they appear on.
- **`var`** is hoisted and initialised to `undefined`.
- **`let`, `const` and `class`** are hoisted but **not initialised**. Accessing them before the declaration line throws a `ReferenceError`. The time between scope start and the declaration is the **Temporal Dead Zone (TDZ)**.
- **Function expressions and arrow functions** follow the rules of the variable that holds them.

```js
sayHi();                 // ✅ 'hi': declaration hoisted with body
function sayHi() { console.log('hi'); }

console.log(a);          // undefined
var a = 5;

console.log(b);          // ❌ ReferenceError: Cannot access 'b' before initialization
let b = 5;

greet();                 // ❌ TypeError: greet is not a function (greet is undefined)
var greet = function () {};

// TDZ even when an outer variable exists:
const name = 'outer';
{
  console.log(name);     // ❌ ReferenceError: inner `name` is in its TDZ
  const name = 'inner';
}
```

**Scenario:** *"Why does this throw even though `name` exists globally?"* The inner block declares its own `name`, which shadows the outer one from the start of the block. Until its declaration runs, it's in the TDZ.

**Tip:** Explain the **execution context**: each function call creates one, with a creation phase (hoisting, scope setup, `this`) and an execution phase. That answer covers hoisting, scope and `this` at once.

---

### 2.4 Execution Context & the Call Stack

**Interview priority:** ⭐⭐

**Explanation**
An **execution context** is the environment code runs in. There's one **global** context, and a new **function** context is created for every call. Each context holds:

- the **variable environment** (its declarations),
- a link to the **outer lexical environment** (this link forms the scope chain),
- the value of **`this`**.

Contexts are pushed onto the **call stack** when a function is called and popped when it returns. Too much recursion overflows the stack.

```js
function a() { b(); }
function b() { c(); }
function c() { console.trace(); }
a();
// stack (top first): c → b → a → global

function forever() { forever(); }
forever(); // RangeError: Maximum call stack size exceeded
```

**Scenario:** *"A recursive tree walk crashes on very deep data."* Convert the recursion to a loop with an explicit stack array, so the depth is limited by heap memory, not the call stack.

**Tip:** JavaScript is single-threaded because it has one call stack. While it's busy, nothing else on that thread runs, including rendering. This leads into the event loop ([14](#14-the-event-loop)).

---

### 2.5 Strict Mode

**Interview priority:** ⭐

**Explanation**
`'use strict'` turns silent mistakes into errors: assigning to an undeclared variable throws instead of creating a global, `this` is `undefined` in plain function calls instead of `window`, and duplicate parameter names are errors. **ES modules and class bodies are strict automatically.**

```js
'use strict';
total = 10;              // ❌ ReferenceError (without strict mode: creates a global)

function f() { return this; }
f();                     // undefined (sloppy mode: window / globalThis)
```

**Tip:** Since modern code is mostly ES modules, you're almost always in strict mode already. That matters for `this` questions.

---

### 2.6 Interview Questions

**Q1. What's the difference between `var`, `let` and `const`?** ⭐
`var` is function-scoped, can be redeclared and is initialised to `undefined` when hoisted. `let` and `const` are block-scoped, can't be redeclared and are in the Temporal Dead Zone until their declaration runs. `const` can't be reassigned, but the object it points to can still be changed.

**Q2. What is hoisting?** ⭐
During the creation phase the engine registers declarations before running code. Function declarations are available with their body, `var` is set to `undefined`, and `let`/`const`/`class` exist but can't be accessed until their declaration line, which is the TDZ. Code isn't physically moved; it's about when bindings are created.

**Q3. What is the Temporal Dead Zone?** ⭐
The period between the start of a scope and the line where a `let`, `const` or `class` is declared. Accessing the variable in that period throws a `ReferenceError`. It exists to catch use-before-declaration bugs that `var` would hide.

**Q4. What is lexical scope?**
A function's access to variables is decided by where it's written in the source, not where it's called. Each function keeps a link to its outer scope, and lookups follow that chain up to global. It's what makes closures possible.

**Q5. Are `let` and `const` hoisted?**
Yes. They're hoisted to the top of their block but left uninitialised. The proof is that an inner `let x` throws when accessed early, even if an outer `x` exists: the inner binding already exists and shadows the outer one.

**Q6. What does this print: `console.log(typeof undeclaredVar); console.log(typeof tdzVar); let tdzVar;`?**
The first prints `'undefined'` because `typeof` is safe on undeclared variables. The second throws a `ReferenceError` because `typeof` is not safe for a variable in its TDZ.

**Q7. What is an execution context?**
The environment a piece of code runs in: its variables, a reference to the outer scope, and the value of `this`. A global context is created first, and each function call creates a new one that's pushed onto the call stack and popped on return.

---

## 3. Type Coercion & Equality

**Interview priority:** ⭐⭐⭐

### 3.1 Double Equals vs Triple Equals vs `Object.is`

**Interview priority:** ⭐⭐⭐

**Explanation**

- `===` (strict): no type conversion. Different types → `false`.
- `==` (loose): converts types first, using a fixed set of rules.
- `Object.is`: like `===`, but `Object.is(NaN, NaN)` is `true` and `Object.is(0, -0)` is `false`. React uses it to compare state.

Key `==` rules:

1. `null == undefined` is `true`, and they equal nothing else.
2. Number vs string → the string becomes a number.
3. Boolean vs anything → the boolean becomes a number first (`true` → 1).
4. Object vs primitive → the object becomes a primitive (`valueOf`, then `toString`).

```js
1 == '1'            // true  ('1' → 1)
0 == ''             // true  ('' → 0)
0 == '0'            // true
'' == '0'           // false (both strings, compared as strings)
false == '0'        // true  (false → 0, '0' → 0)
null == 0           // false (null only equals undefined)
null >= 0           // true  (relational operators DO convert null → 0)
[] == false         // true  ([] → '' → 0, false → 0)
[] == ![]           // true  (![] is false → same as above)
NaN == NaN          // false
```

**Scenario:** *"When is `==` acceptable?"* The one common idiom is `x == null`, which checks for both `null` and `undefined`. Otherwise use `===`.

**Tip:** Equality comparison of objects (`==` or `===`) only checks the reference, never the contents.

---

### 3.2 Truthy & Falsy

**Interview priority:** ⭐⭐⭐

**Explanation**
In a boolean context (`if`, `&&`, `||`, `!`), values are converted to booleans. There are exactly **8 falsy values**; everything else is truthy:

`false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, `NaN`

```js
Boolean([])      // true  ← empty array is truthy
Boolean({})      // true
Boolean('0')     // true  ← non-empty string
Boolean(' ')     // true

// && and || return one of the operands, not a boolean:
'a' && 'b'       // 'b'
0 || 'default'   // 'default'
0 ?? 'default'   // 0  ← ?? only skips null/undefined
```

**Scenario:** *"A quantity of 0 is replaced by the default 1."* The code used `qty || 1`. Use `qty ?? 1` so only `null`/`undefined` fall back.

**Tip:** In React, `{count && <Badge />}` renders `0` when count is 0, because `&&` returns the falsy operand. Use `{count > 0 && ...}`.

---

### 3.3 Implicit Conversion Rules (`+`, `-`, Objects to Primitives)

**Interview priority:** ⭐⭐

**Explanation**

- `+` with **any string** operand does string concatenation. Otherwise it adds numbers.
- `-`, `*`, `/`, `%` always convert to numbers.
- Objects become primitives via `Symbol.toPrimitive`, then `valueOf()`, then `toString()`. Arrays become comma-joined strings; plain objects become `'[object Object]'`.

```js
1 + '2'          // '12'
'3' - 1          // 2
'3' * '2'        // 6
true + 1         // 2
[] + []          // ''
[] + {}          // '[object Object]'
[1, 2] + [3]     // '1,23'
+'42'            // 42   (unary + converts to number)
+''              // 0
+'abc'           // NaN
'b' + 'a' + +'a' + 'a'  // 'baNaNa'

const price = { valueOf() { return 100; }, toString() { return '$100'; } };
price + 1        // 101   (valueOf preferred for +)
`${price}`       // '$100' (template literal prefers toString)
```

**Tip:** Prefer explicit conversion (`Number(x)`, `String(x)`, `Boolean(x)`) so readers don't need to know these rules.

---

### 3.4 Interview Questions

**Q1. What's the difference between `==` and `===`?** ⭐
`===` compares value and type with no conversion. `==` converts the operands to a common type first, following rules like "string vs number converts the string to a number". Use `===` by default; `x == null` is the one common exception because it checks for both null and undefined.

**Q2. List the falsy values.** ⭐
`false`, `0`, `-0`, `0n`, `''`, `null`, `undefined` and `NaN`. Everything else is truthy, including `[]`, `{}`, `'0'` and `'false'`.

**Q3. Why is `[] == ![]` true?** ⭐
`![]` is `false` because `[]` is truthy. Then `[] == false`: the boolean becomes 0, the array becomes `''` and then 0. So it's `0 == 0`, which is true.

**Q4. What's the difference between `||` and `??`?**
`||` falls back on any falsy value, so `0` and `''` get replaced. `??` only falls back on `null` or `undefined`, which is usually what you want for defaults.

**Q5. What does `Object.is` do differently from `===`?**
Two edge cases: `Object.is(NaN, NaN)` is true and `Object.is(0, -0)` is false. Otherwise it's the same as `===`. React uses `Object.is` to decide whether state changed.

**Q6. What is `'5' + 3` and `'5' - 3`?**
`'53'` and `2`. `+` concatenates if either side is a string; `-` only works with numbers, so it converts `'5'` to 5.

---

## 4. Functions

**Interview priority:** ⭐⭐⭐

### 4.1 Declarations, Expressions & Arrow Functions

**Interview priority:** ⭐⭐⭐

**Explanation**

| | Declaration | Expression | Arrow |
|---|---|---|---|
| Hoisted with body | Yes | No | No |
| Own `this` | Yes (by call site) | Yes | No, uses the outer `this` |
| `arguments` object | Yes | Yes | No (use rest `...args`) |
| Can be used with `new` | Yes | Yes | No |
| Has `prototype` | Yes | Yes | No |

```js
function add(a, b) { return a + b; }          // declaration
const sub = function (a, b) { return a - b; }; // expression
const mul = (a, b) => a * b;                   // arrow, implicit return
const makeObj = () => ({ id: 1 });             // wrap object literal in ()

// Named function expression: name only visible inside (useful for recursion & stack traces)
const fact = function f(n) { return n <= 1 ? 1 : n * f(n - 1); };
```

**Scenario:** *"Should object methods be arrow functions?"* No. Arrow functions don't get their own `this`, so `this` inside one won't be the object. Use method shorthand (`greet() {}`), and use arrows for callbacks inside methods.

**Tip:** Default to arrows for callbacks and small helpers; use declarations for top-level named functions (hoisting and readable stack traces).

---

### 4.2 First-Class & Higher-Order Functions

**Interview priority:** ⭐⭐⭐

**Explanation**
Functions are **first-class**: they're values that can be stored in variables, passed as arguments and returned from other functions. A **higher-order function** (HOF) takes or returns a function. `map`, `filter`, `setTimeout`, `addEventListener` and debounce are all HOFs.

```js
// Takes a function
const twice = (fn, x) => fn(fn(x));
twice(n => n * 3, 2); // 18

// Returns a function
const multiplier = factor => n => n * factor;
const double = multiplier(2);
double(5); // 10

// Functions are objects: they can have properties
function track() { track.calls = (track.calls || 0) + 1; }
```

**Scenario:** *"Add logging around any function without changing it."*

```js
const withLogging = fn => (...args) => {
  console.log(`calling ${fn.name}`, args);
  const result = fn(...args);
  console.log('result', result);
  return result;
};
const loggedAdd = withLogging(add);
```

**Tip:** This "wrap a function" idea is the basis of debounce, throttle, memoize and `once` ([24](#24-functional-patterns-currying-compose-debounce--throttle)).

---

### 4.3 Parameters: Default, Rest & the `arguments` Object

**Interview priority:** ⭐⭐

**Explanation**

- **Default parameters** apply only when the argument is `undefined` (not `null`).
- **Rest parameters** (`...args`) collect remaining arguments into a **real array**.
- **`arguments`** is an old array-like object (no `map`), not available in arrow functions.
- `fn.length` is the number of parameters **before** the first default or rest parameter.

```js
function greet(name = 'guest', ...tags) {
  return `${name} [${tags.join(',')}]`;
}
greet();                  // 'guest []'
greet(undefined, 'a');    // 'guest [a]'
greet(null);              // 'null []' ← null doesn't trigger the default

function old() { return Array.from(arguments).map(x => x * 2); }

((a, b = 1, c) => {}).length; // 1
```

**Tip:** `fn.length` comes up in currying questions ([24.1](#241-currying)), where it tells you how many arguments to collect.

---

### 4.4 IIFE & Pure Functions

**Interview priority:** ⭐⭐

**Explanation**

- An **IIFE** (Immediately Invoked Function Expression) runs once as soon as it's defined. Before ES modules it was the standard way to create a private scope.
- A **pure function** returns the same output for the same input and has no side effects (no mutation, no I/O). Pure functions are easy to test, cache and run in parallel.

```js
// IIFE: private state, no global leak
const counter = (function () {
  let count = 0;
  return { inc: () => ++count };
})();

// Impure: depends on and changes outside state
let total = 0;
const addToTotal = n => (total += n);

// Pure
const add = (a, b) => a + b;
const addItem = (cart, item) => [...cart, item]; // returns new array, no mutation
```

**Tip:** Reducers in Redux and render functions in React must be pure. That's the connection interviewers look for.

---

### 4.5 Interview Questions

**Q1. What's the difference between a function declaration and a function expression?** ⭐
A declaration is hoisted with its body, so it can be called before it appears. An expression is assigned to a variable, so it follows that variable's hoisting rules: `undefined` for `var`, TDZ for `let`/`const`.

**Q2. How are arrow functions different from regular functions?** ⭐
They have no own `this`, `arguments`, `super` or `prototype`, and they can't be called with `new`. `this` comes from the surrounding scope, which makes them ideal for callbacks but wrong for object methods and constructors.

**Q3. What is a higher-order function?** ⭐
A function that takes a function as an argument or returns one. Examples: `map`, `filter`, `reduce`, `setTimeout`, debounce. It's possible because functions are first-class values in JavaScript.

**Q4. What is a pure function and why does it matter?**
It always returns the same result for the same input and has no side effects. Pure functions are predictable, easy to test, safe to cache (memoise) and required by things like React render and Redux reducers.

**Q5. What's the difference between rest parameters and `arguments`?**
Rest parameters give a real array of only the extra arguments, and work in arrow functions. `arguments` is an array-like object of all arguments, isn't available in arrows, and needs `Array.from` to use array methods.

**Q6. What is an IIFE and is it still useful?**
A function that runs immediately after it's defined, used to create a private scope. ES modules and block scope have mostly replaced it, but it's still used for top-level `async` code in scripts and in older bundles.

---

## 5. Closures

**Interview priority:** ⭐⭐⭐

### 5.1 What Is a Closure?

**Interview priority:** ⭐⭐⭐

**Explanation**
A **closure** is a function together with the **variables from the scope where it was created**. Because of lexical scope ([2.2](#22-scope-global-function-block--the-scope-chain)), an inner function keeps access to its outer function's variables **even after the outer function has returned**. Those variables stay alive in memory as long as the inner function is reachable.

```js
function makeCounter() {
  let count = 0;                  // "closed over"
  return {
    increment: () => ++count,
    get: () => count,
  };
}

const c1 = makeCounter();
c1.increment(); c1.increment();
c1.get();         // 2

const c2 = makeCounter();
c2.get();         // 0 (each call creates a new, separate `count`)
```

**Scenario:** *"Explain closures to a junior developer."* "A function remembers the variables around it when it was created. When `makeCounter` returns, `count` would normally disappear, but the returned functions still reference it, so it stays alive and private."

**Tip:** Closures capture **variables (bindings), not values**. If the variable changes later, the closure sees the new value.

---

### 5.2 Practical Uses: Data Privacy, Factories, Memoization, `once`

**Interview priority:** ⭐⭐⭐

**Explanation**
Closures are how JavaScript does **private state** (before `#private` class fields), **function factories**, **caching** and **event handlers/timers that remember context**.

```js
// 1. Module pattern: private variables
const bank = (() => {
  let balance = 0;                         // not reachable from outside
  return {
    deposit(n) { balance += n; return balance; },
    getBalance: () => balance,
  };
})();

// 2. Memoize: cache lives in the closure
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (!cache.has(key)) cache.set(key, fn.apply(this, args));
    return cache.get(key);
  };
}

// 3. once: run only the first time
function once(fn) {
  let called = false, result;
  return function (...args) {
    if (!called) { called = true; result = fn.apply(this, args); }
    return result;
  };
}
const init = once(() => console.log('init!'));
init(); init(); // logs once
```

**Scenario:** *"Implement a rate limiter that allows at most N calls per minute."* Keep an array of timestamps inside a closure; on each call, drop timestamps older than 60 s and reject if N remain.

**Tip:** `JSON.stringify` keys fail for functions, `undefined` and circular objects; mention that limitation when you write memoize.

---

### 5.3 Closures in Loops: The Classic Bug

**Interview priority:** ⭐⭐⭐

**Explanation**
With `var`, there's **one** `i` for the whole function, so every callback closes over the same variable and sees its final value. With `let`, the loop creates a **new binding per iteration**.

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 3 3 3

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 0 1 2

// Pre-ES6 fix: an IIFE creates a new scope per iteration
for (var i = 0; i < 3; i++) {
  (function (j) {
    setTimeout(() => console.log(j), 0);
  })(i);
}
// 0 1 2

// Or pass it as a setTimeout argument
for (var i = 0; i < 3; i++) setTimeout(console.log, 0, i);
```

**Scenario:** *"Clicking any of the 5 buttons alerts 'Button 5'."* Handlers were attached in a `var` loop. Switch to `let`, or better, use event delegation with a `data-index` attribute ([19.3](#193-event-delegation)).

**Tip:** Explain *why* the timeout matters: the callbacks run after the loop has finished, so they read the variable's value at that point.

---

### 5.4 Closure Pitfalls: Stale Values & Memory

**Interview priority:** ⭐⭐

**Explanation**

- **Stale closures**: a callback created once keeps reading values from the time it was created (React's `useEffect` with `[]` is the famous case).
- **Memory retention**: anything a closure references can't be garbage collected while the closure is alive. A long-lived event listener that closes over a large array keeps that array in memory.

```js
function attach() {
  const bigData = new Array(1e6).fill('*');
  document.getElementById('btn').addEventListener('click', () => {
    console.log(bigData.length);   // bigData lives as long as the listener
  });
}
// Fix: remove the listener when done, or only capture what you need
```

**Tip:** Connect to React: "This is exactly why `useEffect` needs a dependency array and a cleanup function." See [21.2](#212-common-memory-leaks).

---

### 5.5 Interview Questions

**Q1. What is a closure?** ⭐
A function bundled with references to the variables of the scope it was created in. The inner function can still read and update those variables after the outer function has returned. It's a direct result of lexical scope.

**Q2. Give real uses of closures.** ⭐
Private state (module pattern, counters), function factories (`multiplier(2)`), memoization caches, `once`, debounce and throttle timers, event handlers that remember an ID, and partial application/currying.

**Q3. What does `for (var i = 0; i < 3; i++) setTimeout(() => console.log(i))` print, and how do you fix it?** ⭐
`3 3 3`, because `var` creates one shared `i` and the callbacks run after the loop ends. Fix with `let` (a new binding each iteration), an IIFE that captures the value, or by passing `i` as the third argument to `setTimeout`.

**Q4. Can closures cause memory leaks?**
Yes. A closure keeps every variable it references alive. If it's stored somewhere long-lived (a global listener, an interval, a cache) and references large data, that data is never freed. Remove listeners and intervals, and avoid capturing more than needed.

**Q5. Do closures capture values or variables?**
Variables. If the outer variable changes after the closure is created, the closure sees the new value. That's why the `var` loop prints the final value.

**Q6. Write a function that can only be called once.**
Keep a `called` flag and the result in a closure; on first call, run the function and store the result; on later calls, return the stored result. (See `once` in [5.2](#52-practical-uses-data-privacy-factories-memoization-once).)

---

## 6. The `this` Keyword, call, apply & bind

**Interview priority:** ⭐⭐⭐

### 6.1 The Four Binding Rules

**Interview priority:** ⭐⭐⭐

**Explanation**
For a regular function, **`this` is decided by how the function is called**, not where it's written. Check these rules from highest to lowest priority:

1. **`new` binding**: `new Fn()` → `this` is the new object.
2. **Explicit binding**: `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)` → `this` is `obj`.
3. **Implicit binding**: `obj.fn()` → `this` is the object before the dot.
4. **Default binding**: plain `fn()` → `undefined` in strict mode, `globalThis` in sloppy mode.

Arrow functions skip all four rules: they use the `this` of the surrounding scope.

```js
'use strict';
const user = {
  name: 'Ana',
  greet() { return this?.name; },
};

user.greet();                 // 'Ana'      (implicit)
const g = user.greet;
g();                          // undefined  (default: lost the object)
g.call({ name: 'Bo' });       // 'Bo'       (explicit)

function Person(name) { this.name = name; }
new Person('Cy').name;        // 'Cy'       (new)

setTimeout(user.greet, 0);    // not 'Ana': the method is passed without its object (this = window in browsers)
setTimeout(() => user.greet(), 0); // 'Ana'
```

**Scenario:** *"A class method passed as an event handler throws 'Cannot read properties of undefined'."* Passing `this.handleClick` detaches it from the instance. Use an arrow class field (`handleClick = () => {}`), bind in the constructor, or wrap it in an arrow at the call site.

**Tip:** Say "look at the call site" first. It solves 90% of `this` questions.

---

### 6.2 Arrow Functions & Lexical `this`

**Interview priority:** ⭐⭐⭐

**Explanation**
An arrow function has **no `this` of its own**. It uses the `this` of the scope it was defined in, and `call`/`apply`/`bind` can't change it.

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(() => {
      this.seconds++;          // ✅ `this` from start() = timer
    }, 1000);
  },
  startBroken() {
    setInterval(function () {
      this.seconds++;          // ❌ `this` is undefined/globalThis
    }, 1000);
  },
};

const obj = {
  name: 'X',
  arrow: () => this?.name,    // ❌ `this` from module/global scope, not obj
};
obj.arrow();                  // undefined
```

**Tip:** Rule of thumb: methods → regular functions; callbacks inside methods → arrows.

---

### 6.3 `call`, `apply` & `bind`

**Interview priority:** ⭐⭐⭐

**Explanation**

- `fn.call(thisArg, a, b)`: calls now, arguments listed individually.
- `fn.apply(thisArg, [a, b])`: calls now, arguments as an array.
- `fn.bind(thisArg, a)`: **returns a new function** with `this` fixed (and optional preset arguments). It doesn't call anything. A bound function can't be re-bound.

```js
function intro(greeting, punct) { return `${greeting}, I'm ${this.name}${punct}`; }
const ana = { name: 'Ana' };

intro.call(ana, 'Hi', '!');      // "Hi, I'm Ana!"
intro.apply(ana, ['Hey', '.']);  // "Hey, I'm Ana."
const hiAna = intro.bind(ana, 'Hello');
hiAna('?');                      // "Hello, I'm Ana?"

Math.max.apply(null, [3, 7, 2]); // 7 (today: Math.max(...arr))
```

**Polyfill `bind`** (very common):

```js
Function.prototype.myBind = function (context, ...preset) {
  const fn = this;
  return function bound(...later) {
    // If called with `new`, ignore the bound context
    if (this instanceof bound) return new fn(...preset, ...later);
    return fn.apply(context, [...preset, ...later]);
  };
};

Function.prototype.myCall = function (context = globalThis, ...args) {
  const key = Symbol('fn');
  context = Object(context);   // box primitives
  context[key] = this;         // temporarily make fn a method of context
  const result = context[key](...args); // implicit binding does the work
  delete context[key];
  return result;
};
```

**Tip:** The trick in `myCall` is that **implicit binding** (rule 3) sets `this`. Explaining that impresses more than the code itself.

---

### 6.4 Interview Questions

**Q1. How is `this` determined in JavaScript?** ⭐
By how a function is called. In priority order: `new` creates a new object, `call`/`apply`/`bind` set it explicitly, `obj.method()` sets it to `obj`, and a plain call gives `undefined` in strict mode or the global object otherwise. Arrow functions ignore these rules and use `this` from their surrounding scope.

**Q2. What's the difference between `call`, `apply` and `bind`?** ⭐
`call` and `apply` call the function immediately with a given `this`; `call` takes arguments one by one, `apply` takes them as an array. `bind` returns a new function with `this` (and optionally some arguments) fixed, to call later.

**Q3. Why does `this` become undefined when passing a method as a callback?** ⭐
Because you pass the function itself, not a call on the object. When the callback runs, it's a plain function call, so default binding applies. Fix it with `bind`, an arrow wrapper, or an arrow class field.

**Q4. Can you change `this` in an arrow function with `call` or `bind`?**
No. Arrow functions don't have their own `this`; they always use the enclosing scope's. `call` and `bind` still pass the arguments, but the `this` argument is ignored.

**Q5. Implement `Function.prototype.bind`.** ⭐
Store the original function, return a new function that calls it with `apply(context, [...presetArgs, ...newArgs])`. For extra credit, handle `new`: if the bound function is called as a constructor, ignore the bound context. (See [6.3](#63-call-apply--bind).)

**Q6. What is `this` at the top level of an ES module?**
`undefined`. Modules are always strict and don't have a global `this`. In a classic browser script it's `window`, and in a CommonJS file it's `module.exports`.

**Q7. What does this log? `const o = { n: 1, f() { return () => this.n } }; o.f()()`**
`1`. The arrow is created inside `f`, which was called as `o.f()`, so the arrow inherits `this = o`.

---

## 7. Objects in Depth

**Interview priority:** ⭐⭐⭐

### 7.1 Creating Objects & Accessing Properties

**Interview priority:** ⭐⭐

**Explanation**
Objects are collections of **key–value pairs**. Keys are strings or symbols; any other key (like a number) is converted to a string. Ways to create them: literals, constructor functions with `new`, `Object.create(proto)` and classes.

```js
const key = 'role';
const user = {
  name: 'Ana',
  [key]: 'admin',            // computed key
  greet() { return 'hi'; },  // method shorthand
};

user.name;          // dot access
user['name'];       // bracket access: needed for dynamic or invalid identifier keys
user['first-name']; // can't use dot here

const obj = {};
obj[1] = 'a';
obj['1'];           // 'a' (number key became the string '1')

const a = {}, b = {};
obj[a] = 1; obj[b] = 2;
obj['[object Object]'];  // 2: both objects became the same string key!

'name' in user;                  // true (includes inherited properties)
Object.hasOwn(user, 'name');     // true (own properties only, modern hasOwnProperty)
delete user.role;                // removes a property
```

**Tip:** Need object keys? Use a `Map` ([12.1](#121-map-vs-object)).

---

### 7.2 Iterating Objects & Property Order

**Interview priority:** ⭐⭐

**Explanation**

| Method | Own? | Inherited? | Symbols? | Non-enumerable? |
|---|---|---|---|---|
| `for...in` | ✅ | ✅ | ❌ | ❌ |
| `Object.keys/values/entries` | ✅ | ❌ | ❌ | ❌ |
| `Object.getOwnPropertyNames` | ✅ | ❌ | ❌ | ✅ |
| `Reflect.ownKeys` | ✅ | ❌ | ✅ | ✅ |

**Order:** integer-like keys first in ascending order, then string keys in insertion order, then symbols.

```js
const o = { b: 1, 2: 'x', a: 2, 1: 'y' };
Object.keys(o); // ['1', '2', 'b', 'a']

for (const [k, v] of Object.entries(o)) console.log(k, v);

// Transform an object: entries → map → fromEntries
const prices = { apple: 1, pear: 2 };
const doubled = Object.fromEntries(
  Object.entries(prices).map(([k, v]) => [k, v * 2])
);
```

**Tip:** Avoid `for...in` on arrays: it gives string indexes and includes inherited enumerable properties.

---

### 7.3 Shallow vs Deep Copy

**Interview priority:** ⭐⭐⭐

**Explanation**

- **Shallow copy** copies top-level properties; nested objects are still **shared**. Spread `{...o}`, `Object.assign`, `[...arr]` and `arr.slice()` are shallow.
- **Deep copy** recursively copies everything.
    - `structuredClone(o)`: built-in, handles `Date`, `Map`, `Set`, circular references. Can't clone functions, DOM nodes or class prototypes (instances become plain objects).
    - `JSON.parse(JSON.stringify(o))`: drops `undefined`, functions and symbols, turns `Date` into strings, `NaN`/`Infinity` into `null`, and throws on circular references.

```js
const original = { name: 'Ana', address: { city: 'Pune' } };

const shallow = { ...original };
shallow.address.city = 'Delhi';
original.address.city;            // 'Delhi' ❌ shared nested object

const deep = structuredClone(original);
deep.address.city = 'Mumbai';
original.address.city;            // still 'Delhi' ✅
```

**Write your own deep clone** (frequent coding question):

```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value; // primitives & functions
  if (value instanceof Date) return new Date(value);
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);
  if (seen.has(value)) return seen.get(value);                    // circular refs

  const copy = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value));
  seen.set(value, copy);
  for (const key of Reflect.ownKeys(value)) {
    copy[key] = deepClone(value[key], seen);
  }
  return copy;
}
```

**Scenario:** *"Updating a nested field in Redux state doesn't re-render."* The reducer mutated a nested object in place, so the reference didn't change. Copy every level on the path (`{...state, user: {...state.user, name}}`) or use Immer.

**Tip:** Mention the `WeakMap` for circular references: it's the follow-up question every time.

---

### 7.4 Property Descriptors, Freeze, Seal & preventExtensions

**Interview priority:** ⭐⭐

**Explanation**
Every property has a **descriptor**: `value`, `writable`, `enumerable`, `configurable` (or `get`/`set` for accessors).

| | Add props | Delete props | Change values |
|---|---|---|---|
| `Object.preventExtensions` | ❌ | ✅ | ✅ |
| `Object.seal` | ❌ | ❌ | ✅ |
| `Object.freeze` | ❌ | ❌ | ❌ |

All three are **shallow**. Violations fail silently in sloppy mode and throw in strict mode.

```js
const cfg = Object.freeze({ api: '/v1', retry: { max: 3 } });
cfg.api = '/v2';         // ignored (TypeError in strict mode)
cfg.retry.max = 10;      // ✅ works: nested object isn't frozen

function deepFreeze(o) {
  Object.values(o).forEach(v => typeof v === 'object' && v !== null && deepFreeze(v));
  return Object.freeze(o);
}

const account = {};
Object.defineProperty(account, 'id', { value: 42, writable: false, enumerable: false });
Object.keys(account);    // [] (not enumerable)
```

**Tip:** `defineProperty` defaults all flags to `false`; a normal assignment sets them all to `true`.

---

### 7.5 Getters, Setters & Optional Chaining

**Interview priority:** ⭐⭐

**Explanation**
**Getters/setters** run code when a property is read or written: useful for computed values and validation. **Optional chaining** (`?.`) stops and returns `undefined` if the value on its left is `null`/`undefined`.

```js
const temp = {
  _c: 25,
  get f() { return this._c * 9 / 5 + 32; },
  set f(val) { this._c = (val - 32) * 5 / 9; },
};
temp.f;          // 77
temp.f = 212;    // temp._c === 100

const city = user?.address?.city ?? 'Unknown';
user.getName?.();      // call only if the method exists
arr?.[0];              // safe index access
```

**Tip:** Vue 2 reactivity was built on getters/setters (`defineProperty`); Vue 3 uses `Proxy` ([11.5](#115-proxy--reflect)).

---

### 7.6 Interview Questions

**Q1. What's the difference between a shallow and a deep copy?** ⭐
A shallow copy duplicates only the top level, so nested objects are still shared with the original. A deep copy duplicates every level. Spread and `Object.assign` are shallow; `structuredClone` is a built-in deep copy.

**Q2. Why not always use `JSON.parse(JSON.stringify(obj))`?** ⭐
It loses `undefined`, functions and symbols, converts dates to strings, `NaN` and `Infinity` to `null`, drops `Map`/`Set` contents and throws on circular references. `structuredClone` fixes most of these.

**Q3. What's the difference between `Object.freeze` and `Object.seal`?** ⭐
Both prevent adding and deleting properties. `freeze` also makes existing values read-only; `seal` lets you change them. Both are shallow.

**Q4. `in` vs `hasOwnProperty` / `Object.hasOwn`?**
`in` checks the object and its prototype chain. `Object.hasOwn` checks only the object's own properties. Prefer `Object.hasOwn` over `obj.hasOwnProperty` because it works on objects created with `Object.create(null)`.

**Q5. What happens if you use an object as a key in another object?**
It's converted to the string `'[object Object]'`, so every object key collides. Use a `Map`, which keeps keys by reference.

**Q6. Implement a deep clone.** ⭐
Return primitives as-is; handle `Date` and `RegExp`; keep a `WeakMap` of already-cloned objects for circular references; create an array or object with the same prototype; recursively copy each own key. (See [7.3](#73-shallow-vs-deep-copy).)

**Q7. How do you compare two objects for equality?**
`===` compares references only. For contents, write a recursive deep-equal (check types, key counts, then each key recursively), or use a library like Lodash's `isEqual`. See [25.6](#256-deep-equal-flatten-object--get-by-path).

---

## 8. Prototypes & Inheritance

**Interview priority:** ⭐⭐⭐

### 8.1 The Prototype Chain

**Interview priority:** ⭐⭐⭐

**Explanation**
Every object has a hidden link, `[[Prototype]]`, to another object (or `null`). When you read a property that the object doesn't have, the engine follows this link and looks on the prototype, then its prototype, and so on. This is the **prototype chain**, and it's how JavaScript shares methods (**prototypal inheritance**).

- `Object.getPrototypeOf(obj)` (or the legacy `obj.__proto__`) reads the link.
- `Fn.prototype` is the object that becomes the `[[Prototype]]` of instances created with `new Fn()`.
- **Writes** always go to the object itself, never up the chain (which creates **shadowing**).

```js
const arr = [1, 2];
// arr → Array.prototype → Object.prototype → null
Object.getPrototypeOf(arr) === Array.prototype;              // true
Object.getPrototypeOf(Array.prototype) === Object.prototype; // true
arr.hasOwnProperty('map');   // false: map lives on Array.prototype

function Dog(name) { this.name = name; }
Dog.prototype.bark = function () { return `${this.name} barks`; };

const rex = new Dog('Rex');
rex.bark();                                  // found on Dog.prototype
rex.__proto__ === Dog.prototype;             // true
Dog.prototype.constructor === Dog;           // true
```

```
rex { name: 'Rex' }
  │ [[Prototype]]
  ▼
Dog.prototype { bark, constructor: Dog }
  │ [[Prototype]]
  ▼
Object.prototype { toString, hasOwnProperty, ... }
  │ [[Prototype]]
  ▼
null
```

**Scenario:** *"Why put methods on the prototype instead of inside the constructor?"* Methods defined with `this.bark = function(){}` are created once per instance. On the prototype, one function is shared by all instances, which saves memory.

**Tip:** Don't confuse `__proto__` (an object's link) with `prototype` (a property on functions used by `new`).

---

### 8.2 `Object.create` & Prototypal Inheritance

**Interview priority:** ⭐⭐

**Explanation**
`Object.create(proto)` makes a new object whose prototype is `proto`. It's the most direct form of prototypal inheritance. `Object.create(null)` gives an object with **no prototype**, which is a safe dictionary (no inherited `toString` or `__proto__` keys).

```js
const animal = {
  speak() { return `${this.name} makes a sound`; },
};
const cat = Object.create(animal);
cat.name = 'Tom';
cat.speak();             // 'Tom makes a sound'

// Classic constructor inheritance (what `class extends` does under the hood)
function Animal(name) { this.name = name; }
Animal.prototype.speak = function () { return `${this.name} speaks`; };

function Bird(name) {
  Animal.call(this, name);                       // inherit instance props (like super())
}
Bird.prototype = Object.create(Animal.prototype); // inherit methods
Bird.prototype.constructor = Bird;                // fix constructor reference
Bird.prototype.fly = function () { return 'flap'; };

const b = new Bird('Kiwi');
b.speak(); b.fly();
b instanceof Animal;     // true
```

**Tip:** `instanceof` checks whether `Fn.prototype` appears anywhere in the object's prototype chain. Implementing it is a common follow-up:

```js
function myInstanceOf(obj, Ctor) {
  let proto = Object.getPrototypeOf(obj);
  while (proto) {
    if (proto === Ctor.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```

---

### 8.3 What `new` Actually Does

**Interview priority:** ⭐⭐⭐

**Explanation**
`new Fn(args)` does four things:

1. Creates an empty object.
2. Sets its `[[Prototype]]` to `Fn.prototype`.
3. Calls `Fn` with `this` set to that object.
4. Returns the object, **unless** `Fn` explicitly returns another object.

```js
function myNew(Ctor, ...args) {
  const obj = Object.create(Ctor.prototype);   // steps 1 + 2
  const result = Ctor.apply(obj, args);        // step 3
  return result !== null && (typeof result === 'object' || typeof result === 'function')
    ? result                                   // step 4: explicit object wins
    : obj;
}

function User(name) { this.name = name; }
const u = myNew(User, 'Ana');
u instanceof User; // true
```

**Tip:** Returning a primitive from a constructor is ignored; returning an object replaces `this`.

---

### 8.4 Extending Built-ins & Prototype Pollution

**Interview priority:** ⭐

**Explanation**
You *can* add methods to `Array.prototype`, but you shouldn't in application code: it can clash with future standard methods (this famously delayed `Array.prototype.flatten`, renamed to `flat`). Polyfills are the exception.

**Prototype pollution** is a security bug where attacker-controlled keys like `__proto__` get merged into objects, adding properties to `Object.prototype` for every object in the app.

```js
const payload = JSON.parse('{"__proto__": {"isAdmin": true}}');
function unsafeMerge(target, src) {
  for (const k in src) {
    if (typeof src[k] === 'object') unsafeMerge(target[k] ??= {}, src[k]);
    else target[k] = src[k];
  }
}
unsafeMerge({}, payload);
({}).isAdmin; // true 😱 every object now "is admin"

// Defences: skip '__proto__', 'constructor', 'prototype' keys; use Object.create(null) or Map
```

---

### 8.5 Interview Questions

**Q1. What is the prototype chain?** ⭐
Every object links to a prototype object. When a property isn't found on the object, JavaScript looks it up on the prototype, then that object's prototype, until it reaches `null`. That's how methods like `map` are shared by all arrays.

**Q2. What's the difference between `__proto__` and `prototype`?** ⭐
`__proto__` (properly `Object.getPrototypeOf`) is the link every object has to its prototype. `prototype` is a property only on functions; it's the object that will become the `__proto__` of instances created with `new`. So `new Dog().__proto__ === Dog.prototype`.

**Q3. What does the `new` keyword do?** ⭐
Creates an empty object, links it to the constructor's `prototype`, runs the constructor with `this` bound to it, and returns it unless the constructor returns its own object.

**Q4. How do you implement inheritance without classes?**
Call the parent constructor with `Parent.call(this, ...)` for instance properties, set `Child.prototype = Object.create(Parent.prototype)` for methods, and reset `Child.prototype.constructor = Child`.

**Q5. What is `Object.create(null)` used for?**
To create an object with no prototype, so it has no inherited keys like `toString` or `__proto__`. It's a safe dictionary and helps against prototype pollution. A `Map` is often better.

**Q6. How does `instanceof` work?**
It walks the left side's prototype chain and returns true if it finds the right side's `prototype` object. It can be fooled by changing prototypes and doesn't work across iframes (each has its own `Array`), which is why `Array.isArray` exists.

---

## 9. Classes

**Interview priority:** ⭐⭐

### 9.1 Class Syntax Is Sugar over Prototypes

**Interview priority:** ⭐⭐⭐

**Explanation**
`class` is mostly **syntactic sugar** for constructor functions and prototypes: methods go on `ClassName.prototype`. Real differences from constructor functions:

- Classes **must** be called with `new` (calling one directly throws).
- Class bodies are always **strict mode**.
- Class declarations are hoisted but in the **TDZ** (unlike function declarations).
- Methods are **non-enumerable**.

```js
class Animal {
  static count = 0;                  // on the class itself
  #secret = 'hidden';                // truly private field
  legs = 4;                          // public instance field

  constructor(name) {
    this.name = name;
    Animal.count++;
  }
  speak() { return `${this.name} makes a sound`; }   // on Animal.prototype
  get description() { return `${this.name} (${this.legs} legs)`; }
  static create(name) { return new Animal(name); }
  revealSecret() { return this.#secret; }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);                     // must call before using `this`
    this.breed = breed;
  }
  speak() { return `${super.speak()} — woof`; }      // call the parent method
}

typeof Animal;                       // 'function'
new Dog('Rex', 'lab').speak();       // 'Rex makes a sound — woof'
```

**Tip:** In a subclass, using `this` before `super()` throws a `ReferenceError` because the parent constructor is what creates the object.

---

### 9.2 Private Fields, Static Members & Arrow Class Fields

**Interview priority:** ⭐⭐

**Explanation**

- **`#private`** fields are enforced by the language: not reachable from outside, not visible to `Object.keys`, not even through `this['#x']`. `#x in obj` checks if an object has the field.
- **`static`** members belong to the class, not instances. `static {}` blocks run once when the class is defined.
- **Arrow function class fields** are created **per instance** with `this` bound to the instance. Useful for callbacks, at the cost of one function per instance and no `super.method()` access.

```js
class Counter {
  #count = 0;
  static instances = 0;
  static { /* one-time setup */ }

  increment = () => { this.#count++; };   // safe to pass as callback
  get value() { return this.#count; }
  static isCounter(obj) { return #count in obj; }
}

const c = new Counter();
const btnHandler = c.increment;   // no binding issue
btnHandler();
c.value;    // 1
c.#count;   // ❌ SyntaxError
```

**Tip:** TypeScript's `private` keyword is compile-time only; `#private` is runtime-enforced. See the TypeScript guide.

---

### 9.3 Interview Questions

**Q1. Are classes in JavaScript the same as in Java?** ⭐
No. They're syntax over prototypes: methods live on the prototype object and inheritance is the prototype chain. There's no copying of methods into instances, and you can still change a class's prototype at runtime.

**Q2. What's the difference between a class and a constructor function?**
Classes must be called with `new`, are always strict, have non-enumerable methods, sit in the TDZ until declared, and support `extends`/`super`, private `#fields` and static blocks. Otherwise they produce the same prototype structure.

**Q3. Why must you call `super()` before `this` in a subclass constructor?** ⭐
In a derived class, the parent constructor creates and initialises the object. Until `super()` runs, `this` doesn't exist, so accessing it throws a `ReferenceError`.

**Q4. How do you create truly private members?**
Use `#private` fields and methods, which are enforced at runtime. Before that, closures (the module pattern) or `WeakMap`s keyed by instance were used. An underscore prefix is only a convention.

**Q5. What are static methods used for?**
Utilities related to the class but not to one instance: factory methods (`User.fromJSON`), validators, counters and caches. They're called on the class (`Array.from`, `Promise.all`), not on instances.

**Q6. Arrow function vs regular method in a class?**
Regular methods live once on the prototype and get `this` from the call site. Arrow class fields are created per instance with `this` permanently bound, which is handy for event handlers but uses more memory and can't be overridden through `super`.

---

## 10. Arrays & Array Methods

**Interview priority:** ⭐⭐⭐

### 10.1 map, filter, reduce & Friends

**Interview priority:** ⭐⭐⭐

**Explanation**

| Method | Returns | Use for |
|---|---|---|
| `map` | New array, same length | Transform each item |
| `filter` | New array, ≤ length | Keep items matching a test |
| `reduce` | Any single value | Sum, group, build objects |
| `find` / `findIndex` | First match / its index | Look up one item |
| `findLast` / `findLastIndex` | Last match / its index | Search from the end |
| `some` / `every` | Boolean | "Any match?" / "All match?" (stop early) |
| `forEach` | `undefined` | Side effects only; can't `break` |
| `includes` | Boolean | Membership (finds `NaN`, unlike `indexOf`) |
| `flat` / `flatMap` | New array | Flatten nested arrays |

```js
const orders = [
  { id: 1, user: 'ana', total: 40, status: 'paid' },
  { id: 2, user: 'bo',  total: 15, status: 'pending' },
  { id: 3, user: 'ana', total: 25, status: 'paid' },
];

const paidTotal = orders
  .filter(o => o.status === 'paid')
  .map(o => o.total)
  .reduce((sum, t) => sum + t, 0);          // 65

// Group by user with reduce
const byUser = orders.reduce((acc, o) => {
  (acc[o.user] ??= []).push(o);
  return acc;
}, {});

// ES2024: built-in grouping
const grouped = Object.groupBy(orders, o => o.user);

[[1, [2]], [3]].flat(Infinity);             // [1, 2, 3]
['a b', 'c'].flatMap(s => s.split(' '));    // ['a', 'b', 'c']
```

**Scenario:** *"Remove duplicates from an array."* `[...new Set(arr)]` for primitives. For objects by ID: `[...new Map(arr.map(o => [o.id, o])).values()]`.

**Tip:** Always give `reduce` an initial value. Without one, it uses the first element and throws on an empty array.

---

### 10.2 Sorting Pitfalls

**Interview priority:** ⭐⭐

**Explanation**
`sort()` **mutates** the array and, without a comparator, **compares items as strings**. The comparator returns negative (a first), positive (b first) or 0. Sorting is guaranteed **stable** since ES2019.

```js
[10, 9, 1, 100].sort();               // [1, 10, 100, 9] ❌ string order
[10, 9, 1, 100].sort((a, b) => a - b); // [1, 9, 10, 100]

users.sort((a, b) => a.name.localeCompare(b.name)); // strings, locale-aware
users.sort((a, b) => b.age - a.age || a.name.localeCompare(b.name)); // multi-key
```

**Tip:** In React state, `state.items.sort()` mutates state. Use `toSorted()` ([10.3](#103-mutating-vs-non-mutating-methods)).

---

### 10.3 Mutating vs Non-Mutating Methods

**Interview priority:** ⭐⭐⭐

**Explanation**

| Mutates the original | Returns a new array |
|---|---|
| `push`, `pop`, `shift`, `unshift` | `concat`, `slice`, spread `[...a]` |
| `splice` | `toSpliced` (ES2023) |
| `sort` | `toSorted` (ES2023) |
| `reverse` | `toReversed` (ES2023) |
| `fill`, `copyWithin` | `with(index, value)` (ES2023) |

```js
const nums = [3, 1, 2];
const sorted = nums.toSorted();      // [1, 2, 3]; nums unchanged
const replaced = nums.with(0, 99);   // [99, 1, 2]
const removed = nums.toSpliced(1, 1); // [3, 2]

// slice vs splice
nums.slice(0, 2);   // [3, 1]  copy, original intact
nums.splice(0, 2);  // [3, 1]  REMOVED from nums → nums is now [2]

nums.at(-1);        // last item
```

**Scenario:** *"A list sorted for display also reorders the data elsewhere."* `sort` mutated the shared array. Use `toSorted()` or `[...arr].sort()`.

**Tip:** Array-likes (`arguments`, `NodeList`) become real arrays with `Array.from(x)` or `[...x]`.

---

### 10.4 Interview Questions

**Q1. What's the difference between `map` and `forEach`?** ⭐
`map` returns a new array of transformed values and is chainable. `forEach` returns `undefined` and is only for side effects. Neither can be stopped early; use `for...of`, `some` or `find` for that.

**Q2. Explain `reduce` with an example.** ⭐
It runs a callback on each item, passing an accumulator, and returns the final accumulator. Sum: `arr.reduce((s, n) => s + n, 0)`. It can build any shape: objects (grouping, counting), maps or even promises chained in sequence.

**Q3. Why does `[10, 1, 3].sort()` give `[1, 10, 3]`?** ⭐
Without a comparator, `sort` converts items to strings and compares them in Unicode order, so `'10'` comes before `'3'`. Use `sort((a, b) => a - b)`.

**Q4. `slice` vs `splice`?** ⭐
`slice(start, end)` returns a copy of a portion and doesn't change the array. `splice(start, count, ...items)` removes and/or inserts items in place and returns the removed items.

**Q5. How do you remove duplicates from an array?**
`[...new Set(arr)]` for primitives. For objects, deduplicate by a key with a `Map` or `filter` plus a `Set` of seen IDs.

**Q6. What are `toSorted`, `toReversed`, `toSpliced` and `with`?**
ES2023 non-mutating versions of `sort`, `reverse`, `splice` and index assignment. They return a new array, which suits immutable state updates in React or Redux.

**Q7. How do you flatten a nested array?**
`arr.flat(Infinity)`. Without built-ins, recurse: for each item, if it's an array, flatten it and spread the result, otherwise push it. See [25.5](#255-flatten-an-array).

---

## 11. Modern Syntax (ES6 to ES2025)

**Interview priority:** ⭐⭐⭐

### 11.1 Destructuring, Spread & Rest

**Interview priority:** ⭐⭐⭐

**Explanation**

- **Destructuring** unpacks values from arrays (by position) or objects (by name), with defaults and renaming.
- **Spread** (`...`) expands an iterable or object into individual items.
- **Rest** (`...`) collects the remaining items into an array or object.

```js
const user = { id: 1, name: 'Ana', address: { city: 'Pune' }, role: 'admin' };

const { name, role: userRole = 'guest', address: { city } } = user; // rename, default, nested
const { id, ...rest } = user;            // rest = { name, address, role }

const [first, , third = 0, ...others] = [10, 20];  // skip, default
[a, b] = [b, a];                          // swap without temp

function draw({ x = 0, y = 0, color = 'black' } = {}) {}  // options object

const merged = { ...defaults, ...overrides };   // later keys win
const copy = [...arr, newItem];
Math.max(...nums);
```

**Tip:** Destructuring defaults only apply for `undefined`, not `null`, just like default parameters.

---

### 11.2 Template Literals & Tagged Templates

**Interview priority:** ⭐

**Explanation**
Backtick strings support `${expressions}` and multiple lines. A **tagged template** passes the string parts and values to a function, which is how libraries like `styled-components` and `graphql-tag` work.

```js
const total = 40;
`Total: ${total * 1.18}`;

function highlight(strings, ...values) {
  return strings.reduce((out, str, i) => out + str + (values[i] !== undefined ? `<b>${values[i]}</b>` : ''), '');
}
highlight`Hello ${'Ana'}, you owe ${total}`; // 'Hello <b>Ana</b>, you owe <b>40</b>'
```

---

### 11.3 Symbols

**Interview priority:** ⭐

**Explanation**
A `Symbol` is a unique, immutable primitive used as a property key that won't clash with others. **Well-known symbols** let you hook into language behaviour: `Symbol.iterator` (make an object iterable), `Symbol.toPrimitive` (conversion), `Symbol.asyncIterator`.

```js
const id = Symbol('id');
const user = { name: 'Ana', [id]: 123 };
Object.keys(user);       // ['name'] (symbols are skipped)
Symbol('x') === Symbol('x');         // false
Symbol.for('app') === Symbol.for('app'); // true (global registry)
```

---

### 11.4 Newer Features Worth Knowing (ES2020 to ES2025)

**Interview priority:** ⭐⭐

**Explanation**

| Version | Feature | Example |
|---|---|---|
| ES2020 | Optional chaining, `??`, `BigInt`, `Promise.allSettled`, `globalThis`, dynamic `import()` | `a?.b ?? 'x'` |
| ES2021 | `String.replaceAll`, `Promise.any`, logical assignment (`??=`, `&&=` and the OR version), numeric separators | `1_000_000` |
| ES2022 | Class fields, `#private`, `static {}`, top-level `await` in modules, `.at()`, `Object.hasOwn`, `Error` `cause` | `arr.at(-1)` |
| ES2023 | `toSorted`, `toReversed`, `toSpliced`, `with`, `findLast` | `arr.toSorted()` |
| ES2024 | `Object.groupBy`, `Map.groupBy`, `Promise.withResolvers`, resizable `ArrayBuffer` | `Object.groupBy(xs, f)` |
| ES2025 | Iterator helpers, `Set` methods (`union`, `intersection`, `difference`…), `Promise.try`, `RegExp.escape`, JSON modules | `a.union(b)` |

```js
const { promise, resolve, reject } = Promise.withResolvers();

new Set([1, 2]).intersection(new Set([2, 3])); // Set {2}

// Iterator helpers: lazy, work on any iterator
const firstThreeEvens = [1, 2, 3, 4, 5, 6, 7, 8]
  .values()
  .filter(n => n % 2 === 0)
  .take(3)
  .toArray();                     // [2, 4, 6]

opts.timeout ??= 3000;            // assign only if null/undefined
```

**Tip:** You don't need every version number, but naming a couple of recent features (`structuredClone`, `toSorted`, `Object.groupBy`, `Set` methods) shows you keep up.

---

### 11.5 Proxy & Reflect

**Interview priority:** ⭐

**Explanation**
A **Proxy** wraps an object and intercepts operations (get, set, delete, `in`, function calls) through **traps**. **Reflect** provides the default behaviour for each trap. Used for validation, logging, and reactivity (Vue 3, MobX, Immer).

```js
const reactive = (target, onChange) => new Proxy(target, {
  set(obj, key, value, receiver) {
    const ok = Reflect.set(obj, key, value, receiver);
    onChange(key, value);
    return ok;
  },
});

const state = reactive({ count: 0 }, (k, v) => console.log(`${k} → ${v}`));
state.count++;  // logs 'count → 1'
```

---

### 11.6 Interview Questions

**Q1. What's the difference between spread and rest?** ⭐
Same `...` syntax, opposite jobs. Spread expands an array or object into separate items (in calls, array or object literals). Rest collects multiple items into one array or object (in parameters or destructuring).

**Q2. How do you swap two variables without a temporary variable?** ⭐
`[a, b] = [b, a]` with array destructuring.

**Q3. What do optional chaining and nullish coalescing do?** ⭐
`a?.b` returns `undefined` instead of throwing if `a` is null or undefined. `x ?? y` returns `y` only when `x` is null or undefined. Together: `user?.profile?.name ?? 'Anonymous'`.

**Q4. What is a Symbol used for?**
Unique property keys that can't collide with other code, "hidden" metadata (symbols are skipped by `Object.keys` and `JSON.stringify`), and well-known symbols like `Symbol.iterator` that customise language behaviour.

**Q5. What is a Proxy and where is it used?**
An object wrapper whose traps intercept reads, writes and other operations. Vue 3 uses it for reactivity, Immer for drafting immutable updates, and it's useful for validation or logging.

**Q6. Name some recent ECMAScript features.**
`structuredClone`, `Object.groupBy`, `toSorted`/`with`, `Promise.withResolvers`, `Set.prototype.union`/`intersection`, iterator helpers like `.map().take()` on iterators, `Promise.try`, top-level `await`, `#private` fields.

---

## 12. Map, Set, WeakMap & WeakSet

**Interview priority:** ⭐⭐

### 12.1 Map vs Object

**Interview priority:** ⭐⭐

**Explanation**

| | `Object` | `Map` |
|---|---|---|
| Key types | Strings & symbols | **Any** value (objects, functions…) |
| Order | Integer keys first, then insertion | Always insertion order |
| Size | `Object.keys(o).length` | `map.size` |
| Iteration | Needs `Object.entries` | Directly iterable |
| Inherited keys | Yes (`toString`, `__proto__`) | None |
| Frequent add/delete | Slower | Optimised for it |
| JSON support | Native | Convert first |

```js
const visits = new Map();
const userObj = { id: 1 };
visits.set(userObj, 3);         // object as key
visits.get(userObj);            // 3
visits.has(userObj);            // true
for (const [user, count] of visits) {}

const tags = new Set(['js', 'ts', 'js']);   // Set {'js','ts'}
tags.add('react'); tags.has('ts'); tags.size; // 3
```

**Tip:** Use objects for fixed-shape records and JSON; use `Map` for dictionaries with dynamic keys, frequent changes or non-string keys.

---

### 12.2 WeakMap & WeakSet

**Interview priority:** ⭐⭐

**Explanation**
**Weak** collections hold their keys **weakly**: if nothing else references a key object, it can be garbage collected and its entry disappears. Keys must be objects (or non-registered symbols). They're **not iterable** and have no `size`, because their contents can change at any time due to GC.

Uses: caching per object, private data per instance, tracking visited objects (deep clone), DOM node metadata.

```js
const metadata = new WeakMap();
function track(el) { metadata.set(el, { clicks: 0 }); }

let btn = document.querySelector('#buy');
track(btn);
btn.remove(); btn = null;   // entry can now be garbage collected; no leak

// Memoize per object without leaking
const cache = new WeakMap();
function expensive(obj) {
  if (!cache.has(obj)) cache.set(obj, heavyCompute(obj));
  return cache.get(obj);
}
```

**Tip:** `WeakRef` and `FinalizationRegistry` exist for advanced cases, but their timing is unpredictable. Mention them as a "rarely needed" tool.

---

### 12.3 Interview Questions

**Q1. When would you use a Map instead of an object?** ⭐
When keys aren't strings (objects, DOM nodes), when you add and remove keys often, when you need a reliable size and insertion order, or when you want no inherited prototype keys.

**Q2. What's the difference between Map and WeakMap?** ⭐
WeakMap keys must be objects and are held weakly, so entries vanish when the key is no longer referenced anywhere else. That makes WeakMaps leak-free for per-object caches and metadata, but they can't be iterated or sized.

**Q3. How do you remove duplicates with a Set?**
`[...new Set(arr)]` for primitives. Sets compare with SameValueZero (like `===`, but `NaN` equals `NaN`), so two different objects with the same content are both kept.

**Q4. Why isn't a WeakMap iterable?**
Its entries can disappear at any moment when garbage collection runs, so iteration results would be unpredictable and would reveal GC timing.

**Q5. What new Set methods arrived in ES2025?**
`union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf` and `isDisjointFrom`, which return new Sets or booleans.

---

## 13. Iterators & Generators

**Interview priority:** ⭐

### 13.1 The Iteration Protocol

**Interview priority:** ⭐

**Explanation**
An object is **iterable** if it has a `[Symbol.iterator]()` method returning an **iterator**: an object with `next()` that returns `{ value, done }`. `for...of`, spread, destructuring, `Array.from`, `Promise.all` and `new Map(...)` all use this protocol. Arrays, strings, Maps, Sets and NodeLists are iterable; plain objects are not.

```js
const range = {
  from: 1, to: 3,
  [Symbol.iterator]() {
    let current = this.from, last = this.to;
    return {
      next: () => current <= last
        ? { value: current++, done: false }
        : { value: undefined, done: true },
    };
  },
};
[...range];               // [1, 2, 3]
for (const n of range) {} // works
```

---

### 13.2 Generators

**Interview priority:** ⭐

**Explanation**
A **generator** (`function*`) can pause at `yield` and resume later. Calling it returns an iterator. Generators make lazy and infinite sequences easy, and they were the basis for `async/await` (and Redux-Saga).

```js
function* idGenerator() {
  let id = 1;
  while (true) yield id++;   // infinite but lazy
}
const ids = idGenerator();
ids.next().value; // 1
ids.next().value; // 2

function* take(iter, n) { for (const x of iter) { if (n-- <= 0) return; yield x; } }
[...take(idGenerator(), 3)]; // [1, 2, 3]

// Async generator: paginate an API
async function* fetchPages(url) {
  while (url) {
    const res = await fetch(url).then(r => r.json());
    yield res.items;
    url = res.next;
  }
}
for await (const items of fetchPages('/api/orders')) render(items);
```

---

### 13.3 Interview Questions

**Q1. What's the difference between `for...in` and `for...of`?** ⭐
`for...in` loops over enumerable property **keys** of an object, including inherited ones. `for...of` loops over **values** of an iterable (arrays, strings, Maps, Sets) using `Symbol.iterator`. Plain objects aren't iterable, so `for...of` on them throws.

**Q2. What is a generator?**
A function declared with `function*` that can pause at `yield` and resume when `next()` is called. It returns an iterator and is useful for lazy or infinite sequences.

**Q3. How do you make an object iterable?**
Add a `[Symbol.iterator]` method that returns an object with a `next()` method returning `{ value, done }`. Writing it as a generator (`*[Symbol.iterator]() { yield ... }`) is the shortest way.

**Q4. What is `for await...of`?**
A loop over async iterables, such as async generators or streams, that awaits each value. Good for paginated APIs or reading a `ReadableStream` chunk by chunk.

**Q5. How are generators related to async/await?**
`async/await` behaves like a generator that yields promises with a runner that resumes it when each promise settles. Libraries like `co` did exactly that before `async` functions existed.

---

## 14. The Event Loop

**Interview priority:** ⭐⭐⭐

### 14.1 Call Stack, Web APIs & Queues

**Interview priority:** ⭐⭐⭐

**Explanation**
JavaScript runs on **one thread with one call stack**, yet handles timers, network and clicks without blocking. The pieces:

- **Call stack**: runs synchronous code, one frame at a time ([2.4](#24-execution-context--the-call-stack)).
- **Web APIs / host APIs**: the browser (or Node's libuv) does the waiting: timers, `fetch`, DOM events. They run outside the JS thread.
- **Task (macrotask) queue**: callbacks from `setTimeout`, `setInterval`, I/O, UI events, `MessageChannel`.
- **Microtask queue**: promise callbacks (`.then`, `await` continuations), `queueMicrotask`, `MutationObserver`.
- **Event loop**: whenever the stack is empty, it runs microtasks, then takes the next task.

```
              ┌──────────────┐
  sync code ─►│  Call Stack  │──── calls ───► Web APIs (timer, fetch, DOM)
              └──────▲───────┘                       │ when done
                     │                               ▼
                     │                  ┌────────────────────────┐
                     │ event loop:      │ Microtask queue        │ ◄─ promises
                     └── stack empty? ──┤ (drain ALL)            │
                                        ├────────────────────────┤
                                        │ Task queue (take ONE)  │ ◄─ timers, events
                                        └────────────────────────┘
```

**One loop iteration:** run one task → run **all** microtasks (including ones added meanwhile) → render if needed (`requestAnimationFrame`, style, layout, paint) → next task.

**Scenario:** *"A heavy loop freezes the page for 3 seconds."* While the stack is busy, the event loop can't run click handlers or render. Split the work into chunks (`setTimeout`/`scheduler.yield()`), or move it to a Web Worker ([20.4](#204-web-workers--requestanimationframe)).

**Tip:** `setTimeout(fn, 0)` means "at least 0 ms, after the current task and all microtasks", not "immediately". Browsers also clamp nested timers to ≥ 4 ms.

---

### 14.2 Microtasks vs Macrotasks

**Interview priority:** ⭐⭐⭐

**Explanation**
**Microtasks always run before the next macrotask.** The whole microtask queue is drained, even if microtasks add more microtasks, so an endless chain of microtasks can starve rendering.

```js
console.log('1: sync');

setTimeout(() => console.log('2: timeout (macrotask)'), 0);

Promise.resolve()
  .then(() => console.log('3: then (microtask)'))
  .then(() => console.log('4: then 2 (microtask)'));

queueMicrotask(() => console.log('5: queueMicrotask'));

console.log('6: sync');

// Output:
// 1: sync
// 6: sync
// 3: then (microtask)
// 5: queueMicrotask
// 4: then 2 (microtask)   ← queued when 3 finished, still before the timeout
// 2: timeout (macrotask)
```

**The method for any output question:**

1. Run all synchronous code top to bottom (including the body of `new Promise(executor)` and code before the first `await`).
2. Run microtasks in the order they were queued.
3. Run one macrotask, then drain microtasks again; repeat.

**Node.js extras:** `process.nextTick` runs **before** promise microtasks. `setImmediate` runs in the "check" phase after I/O. At the top level, the order of `setTimeout(0)` vs `setImmediate` isn't guaranteed; inside an I/O callback, `setImmediate` always runs first.

**Tip:** Practice predicting output; see [26](#26-output-based-predict-the-output-questions) for more.

---

### 14.3 Rendering & `requestAnimationFrame` in the Loop

**Interview priority:** ⭐⭐

**Explanation**
The browser tries to render about every 16.7 ms (60 fps), **between tasks**. `requestAnimationFrame` callbacks run right before the next paint, which makes them the right place for visual updates. A microtask loop that never ends blocks rendering forever; a `setTimeout` loop doesn't.

```js
// ❌ Freezes the tab: microtasks never let rendering happen
function loopMicro() { Promise.resolve().then(loopMicro); }

// ✅ UI stays responsive: each call is a new task
function loopTask() { setTimeout(loopTask, 0); }

// ✅ Smooth animation synced with the display
function animate(t) {
  box.style.transform = `translateX(${(t / 10) % 300}px)`;
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

---

### 14.4 Interview Questions

**Q1. Explain the event loop.** ⭐
JavaScript has a single call stack. Async work like timers and network requests is handed to the browser or Node, which queues a callback when it's done. Whenever the stack is empty, the event loop first runs every queued microtask (promise callbacks), then takes one macrotask (timer, event, I/O), then may render, and repeats.

**Q2. What's the difference between microtasks and macrotasks?** ⭐
Microtasks (promise `.then`, `await` continuations, `queueMicrotask`) all run as soon as the current task finishes, before anything else. Macrotasks (`setTimeout`, `setInterval`, events, I/O) run one per loop iteration. So a resolved promise always runs before a `setTimeout(0)`.

**Q3. Why doesn't `setTimeout(fn, 0)` run immediately?** ⭐
It schedules a macrotask. It can only run after the current synchronous code finishes and all microtasks are drained. The delay is a minimum, and nested timers are clamped to 4 ms.

**Q4. Is JavaScript single-threaded? How does it do async work?**
The JavaScript execution is single-threaded: one call stack. But the runtime (browser or Node) has other threads for networking, timers and file I/O. JS starts the work, carries on, and gets the result back through the queues. Web Workers add real extra JS threads.

**Q5. Can microtasks block rendering?**
Yes. The microtask queue is drained completely before rendering, so a chain of promises that keeps queuing new ones will freeze the page. Long synchronous code does the same.

**Q6. In Node, what runs first: `process.nextTick` or `Promise.then`?**
`process.nextTick`. Node drains the nextTick queue before the promise microtask queue.

**Q7. How do you keep the UI responsive during heavy computation?**
Break the work into chunks and yield between them (`setTimeout`, `scheduler.yield()` where supported, or `requestIdleCallback`), or move it off the main thread to a Web Worker.

---

## 15. Callbacks & Promises

**Interview priority:** ⭐⭐⭐

### 15.1 Callbacks & Callback Hell

**Interview priority:** ⭐⭐

**Explanation**
A **callback** is a function passed to be called later. For async code, nested callbacks lead to **callback hell** (the "pyramid of doom") and **inversion of control**: you trust the other code to call your callback exactly once, with the right arguments, and to report errors. Node used the **error-first** convention `(err, result)`.

```js
getUser(id, (err, user) => {
  if (err) return handle(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handle(err);
    getInvoice(orders[0].id, (err, invoice) => {
      if (err) return handle(err);
      render(invoice);                  // pyramid of doom
    });
  });
});

// Same flow with promises / async-await
const user = await getUser(id);
const orders = await getOrders(user.id);
render(await getInvoice(orders[0].id));
```

**Tip:** Promisify a callback API:

```js
const promisify = fn => (...args) =>
  new Promise((resolve, reject) =>
    fn(...args, (err, result) => (err ? reject(err) : resolve(result))));
```

---

### 15.2 Promise States & Chaining

**Interview priority:** ⭐⭐⭐

**Explanation**
A **Promise** represents a value that will be available later. It has three states: **pending**, then either **fulfilled** (with a value) or **rejected** (with a reason). Once settled, it never changes.

- The **executor** passed to `new Promise` runs **synchronously**.
- `.then(onFulfilled, onRejected)` returns a **new promise**, which is what makes chaining work.
- Returning a value from `.then` passes it on; returning a promise **waits** for it; throwing rejects the next promise.
- `.catch(fn)` is `.then(undefined, fn)`. `.finally(fn)` runs either way and passes the original result through.

```js
const wait = ms => new Promise(resolve => setTimeout(resolve, ms));

fetchUser(1)
  .then(user => fetchOrders(user.id))    // returns a promise → chain waits
  .then(orders => orders.length)          // returns a value → passed on
  .then(count => { if (!count) throw new Error('No orders'); return count; })
  .catch(err => { console.error(err); return 0; })  // recover; chain continues
  .finally(() => hideSpinner());

// Common mistake: forgetting to return
fetchUser(1).then(user => { fetchOrders(user.id); })  // ❌ next .then gets undefined
            .then(orders => console.log(orders));
```

**Scenario:** *"Errors in a promise chain disappear silently."* A `.then` didn't return its inner promise, or there's no `.catch` at the end. Return every promise and end chains with `.catch`; also listen for `unhandledrejection` to log missed errors.

**Tip:** A `.catch` in the middle of a chain **recovers**: later `.then`s run with whatever the catch returned.

---

### 15.3 Promise.all, allSettled, race & any

**Interview priority:** ⭐⭐⭐

**Explanation**

| Combinator | Resolves when | Rejects when | Use for |
|---|---|---|---|
| `Promise.all` | **All** fulfil (array of values, in input order) | **Any** rejects (fail fast) | Parallel requests that all must succeed |
| `Promise.allSettled` | **All** settle (array of `{status, value/reason}`) | Never | Batch where partial failure is fine |
| `Promise.race` | **First to settle**, either way | First to settle is a rejection | Timeouts |
| `Promise.any` | **First to fulfil** | **All** reject (`AggregateError`) | Fastest mirror / fallback sources |

```js
const [user, posts] = await Promise.all([getUser(), getPosts()]);

const results = await Promise.allSettled(ids.map(fetchItem));
const ok = results.filter(r => r.status === 'fulfilled').map(r => r.value);

const withTimeout = (p, ms) => Promise.race([
  p,
  new Promise((_, reject) => setTimeout(() => reject(new Error('Timeout')), ms)),
]);

const fastest = await Promise.any([fetch(cdn1), fetch(cdn2)]);
```

**Scenario:** *"A dashboard loads 6 widgets; if one API fails, the whole page shows an error."* `Promise.all` fails fast. Use `allSettled` and show an error state only in the failed widget.

**Tip:** `Promise.all` doesn't cancel the other requests when one fails. They keep running; use `AbortController` to cancel them ([20.3](#203-fetch-abortcontroller--cors)).

---

### 15.4 Interview Questions

**Q1. What is a promise, and what are its states?** ⭐
An object representing the eventual result of an async operation. It starts **pending** and settles once into **fulfilled** with a value or **rejected** with a reason. Handlers attached with `.then`/`.catch` run as microtasks after it settles.

**Q2. `Promise.all` vs `Promise.allSettled`?** ⭐
`all` resolves with every value when all fulfil, but rejects as soon as one rejects. `allSettled` always waits for all of them and gives each one's status and value or reason, so you can handle partial failures.

**Q3. `Promise.race` vs `Promise.any`?** ⭐
`race` settles with the first promise to settle, even if it's a rejection. `any` resolves with the first to **fulfil** and only rejects (with `AggregateError`) if all reject.

**Q4. Does the promise executor run synchronously?**
Yes. `new Promise(fn)` calls `fn` immediately. Only the `.then` callbacks are asynchronous (microtasks), even if the promise is already resolved.

**Q5. What happens if you throw inside `.then`?**
The promise returned by that `.then` rejects with the error, skipping later `.then` handlers until a `.catch` (or `onRejected`) handles it.

**Q6. Implement `Promise.all`.** ⭐
Return a new promise; keep a results array and a counter; for each input (wrapped with `Promise.resolve`), on fulfil store the value at its index and resolve when the counter reaches the length; on any reject, reject immediately. Resolve right away for an empty input. See [25.3](#253-promiseall-allsettled--race-polyfills).

**Q7. How do you convert a callback API to promises?**
Wrap it in `new Promise((resolve, reject) => fn(...args, (err, data) => err ? reject(err) : resolve(data)))`. Node provides `util.promisify` for error-first callbacks.

---

## 16. Async/Await

**Interview priority:** ⭐⭐⭐

### 16.1 How async/await Works

**Interview priority:** ⭐⭐⭐

**Explanation**
`async/await` is syntax on top of promises:

- An `async` function **always returns a promise**. Returned values are wrapped; thrown errors become rejections.
- `await` pauses **that function only** until the promise settles, then resumes it as a **microtask**. The rest of the program keeps running.
- Code before the first `await` runs **synchronously**.

```js
async function load() {
  console.log('B');
  const data = await Promise.resolve('data');  // pause here
  console.log('D', data);
  return data;                                  // load() resolves with 'data'
}

console.log('A');
load().then(v => console.log('E', v));
console.log('C');
// A B C D data E data
```

**Tip:** `await` on a non-promise value still yields: it wraps the value in a resolved promise and resumes in a microtask.

---

### 16.2 Sequential vs Parallel

**Interview priority:** ⭐⭐⭐

**Explanation**
Awaiting one call after another runs them **sequentially** even if they don't depend on each other. Start them together and await all of them.

```js
// ❌ Sequential: ~2s
const user = await getUser();     // 1s
const posts = await getPosts();   // 1s

// ✅ Parallel: ~1s
const [user2, posts2] = await Promise.all([getUser(), getPosts()]);

// ❌ forEach doesn't wait for async callbacks
ids.forEach(async id => await save(id));
console.log('done?'); // runs before any save finishes

// ✅ Sequential when order matters
for (const id of ids) await save(id);

// ✅ Parallel
await Promise.all(ids.map(id => save(id)));
```

**Scenario:** *"Upload 500 files but the server allows only 5 at a time."* Neither fully sequential nor `Promise.all` on all 500. Use a **concurrency limiter** that keeps 5 in flight:

```js
async function mapWithLimit(items, limit, worker) {
  const results = new Array(items.length);
  let next = 0;
  async function runner() {
    while (next < items.length) {
      const i = next++;
      results[i] = await worker(items[i], i);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, runner));
  return results;
}
await mapWithLimit(files, 5, upload);
```

**Tip:** The concurrency limiter is a favourite senior-level coding question. Also see the promise pool in [25.4](#254-retry-with-backoff--promise-pool).

---

### 16.3 Error Handling with async/await

**Interview priority:** ⭐⭐⭐

**Explanation**
Use `try/catch/finally` around `await`. A rejected promise that's never awaited or caught becomes an **unhandled rejection** (a warning in browsers; it crashes the process in Node 15+).

```js
async function loadProfile(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);   // fetch doesn't reject on 404/500
    return await res.json();
  } catch (err) {
    reportError(err);
    return null;
  } finally {
    setLoading(false);
  }
}

// Go-style helper to avoid nested try/catch
const to = p => p.then(d => [null, d], e => [e, null]);
const [err, user] = await to(getUser());
```

**Tip:** `return await` inside `try` matters: `return promise` without `await` lets the rejection escape the `catch` block.

---

### 16.4 Interview Questions

**Q1. What does an `async` function return?** ⭐
Always a promise. A returned value becomes the fulfilled value; a thrown error becomes the rejection reason.

**Q2. How does `await` affect the event loop?** ⭐
It pauses only the current async function. The function's continuation is scheduled as a microtask when the awaited promise settles, and the rest of the program carries on in the meantime. It never blocks the thread.

**Q3. How do you run async operations in parallel with `await`?** ⭐
Start them first, then await together: `await Promise.all([a(), b()])`. Writing `await a(); await b();` runs them one after the other.

**Q4. Why doesn't `forEach` work with `async` callbacks?**
`forEach` ignores the returned promises and doesn't wait for them. Use `for...of` with `await` for sequential work, or `Promise.all(arr.map(...))` for parallel work.

**Q5. How do you handle errors in async/await?**
`try/catch` around the awaited calls, plus `finally` for cleanup. For parallel calls, `Promise.allSettled` or a catch on each promise. Always check `res.ok` with `fetch`, since it doesn't reject on HTTP errors.

**Q6. How would you limit concurrency to N requests at a time?** ⭐
Start N "worker" loops that each pull the next item from a shared index until none remain, store results by index, and await all workers with `Promise.all`. (See [16.2](#162-sequential-vs-parallel).)

**Q7. Is there a difference between `return promise` and `return await promise`?**
Inside `try/catch`, yes: only `return await` lets the `catch` handle a rejection. Outside `try`, the result is the same; `return await` just adds a clearer stack trace.

---

## 17. Error Handling

**Interview priority:** ⭐⭐

### 17.1 try/catch/finally & Error Types

**Interview priority:** ⭐⭐

**Explanation**
Built-in error types: `Error`, `TypeError` (wrong type, e.g. calling `undefined`), `ReferenceError` (unknown variable or TDZ), `SyntaxError`, `RangeError` (stack overflow, invalid length), `URIError`, `AggregateError` (from `Promise.any`).

- `try/catch` only catches **synchronous** errors in its block, and awaited promise rejections. It doesn't catch errors thrown later inside a `setTimeout` callback.
- `finally` always runs; a `return` in `finally` **overrides** the `try`'s return.

```js
try {
  setTimeout(() => { throw new Error('late'); }, 0);
} catch (e) {
  // ❌ never reached: the error is thrown later, in another task
}

function f() {
  try { return 'try'; }
  finally { return 'finally'; }   // overrides
}
f(); // 'finally'
```

---

### 17.2 Custom Errors & Global Handlers

**Interview priority:** ⭐⭐

**Explanation**
Extend `Error` for domain errors so callers can branch with `instanceof`. Use `cause` (ES2022) to wrap a lower-level error without losing it. Catch everything else globally for logging.

```js
class HttpError extends Error {
  constructor(status, message, options) {
    super(message, options);       // options = { cause }
    this.name = 'HttpError';
    this.status = status;
  }
}

try {
  await saveOrder();
} catch (err) {
  throw new HttpError(500, 'Order failed', { cause: err });
}

// Global safety nets (browser)
window.addEventListener('error', e => report(e.error));
window.addEventListener('unhandledrejection', e => report(e.reason));
// Node: process.on('uncaughtException'), process.on('unhandledRejection')
```

**Tip:** Throw `Error` objects, not strings. Only `Error` objects carry a stack trace.

---

### 17.3 Interview Questions

**Q1. Can `try/catch` catch errors from a `setTimeout` callback?** ⭐
No. The callback runs later in a different task, after the `try` block has finished. Put the `try/catch` inside the callback, or use promises with `await`.

**Q2. What happens if `finally` has a `return`?**
It overrides any value returned or error thrown in `try` or `catch`. That can silently swallow errors, so avoid returning from `finally`.

**Q3. How do you create a custom error?**
Extend `Error`, call `super(message, { cause })`, set `this.name` and add your own fields like `status`. Callers can then use `instanceof`.

**Q4. How do you catch unhandled promise rejections?**
In the browser, listen for `unhandledrejection` on `window`; in Node, `process.on('unhandledRejection')`. Use them for logging, not as normal error handling.

**Q5. Difference between `TypeError` and `ReferenceError`?** ⭐
`ReferenceError`: the variable doesn't exist or is in its TDZ. `TypeError`: the variable exists but the operation is invalid for its type, such as calling `undefined()` or reading a property of `null`.

---

## 18. Modules

**Interview priority:** ⭐⭐

### 18.1 ES Modules vs CommonJS

**Interview priority:** ⭐⭐⭐

**Explanation**

| | CommonJS (CJS) | ES Modules (ESM) |
|---|---|---|
| Syntax | `require` / `module.exports` | `import` / `export` |
| Loading | Synchronous, at runtime | Asynchronous, analysed **before** running |
| Imports are | A **copy** of the exported value | **Live bindings** (read-only views of the export) |
| Static analysis | Hard (require can be dynamic) | Easy, enables **tree shaking** |
| Top-level `this` | `module.exports` | `undefined` |
| Top-level `await` | No | Yes |
| Where | Node (legacy default) | Browsers, Node, bundlers: the standard |

```js
// math.mjs (ESM)
export let count = 0;
export const inc = () => count++;
export default function add(a, b) { return a + b; }

// main.mjs
import add, { count, inc } from './math.mjs';
inc();
console.log(count); // 1 (live binding)

// CJS
const { inc: incC, count: countC } = require('./math.cjs');
incC();
console.log(countC); // 0 (copied value)

// Dynamic import: loads on demand, returns a promise
const { Chart } = await import('./chart.js');
```

**Tip:** Recent Node versions can `require()` ESM modules synchronously (as long as they don't use top-level await), which eases the CJS→ESM migration.

---

### 18.2 Tree Shaking, Code Splitting & Circular Imports

**Interview priority:** ⭐⭐

**Explanation**

- **Tree shaking**: bundlers remove unused exports. It needs ESM (static imports) and code without side effects (`"sideEffects": false` in package.json helps).
- **Code splitting**: `import()` creates a separate chunk loaded on demand (per route, per heavy feature).
- **Circular imports**: with ESM, a module may run while another it depends on hasn't finished, so some imports are still in the TDZ. Fix by extracting shared code into a third module.

```js
import { debounce } from 'lodash-es';  // ✅ tree-shakable
import _ from 'lodash';                // ❌ pulls the whole library

button.addEventListener('click', async () => {
  const { openEditor } = await import('./editor.js'); // loaded only when needed
  openEditor();
});
```

---

### 18.3 Interview Questions

**Q1. What's the difference between CommonJS and ES modules?** ⭐
CJS uses `require`/`module.exports`, loads synchronously at runtime, and gives copies of values. ESM uses `import`/`export`, is analysed statically before execution (enabling tree shaking), loads asynchronously, and gives live read-only bindings. ESM is the standard for browsers and modern Node.

**Q2. What is tree shaking?** ⭐
Removing unused exports from the final bundle. It works because ESM imports are static, so the bundler knows what's used. Side effects and CJS can prevent it.

**Q3. Named vs default exports?**
A module can have many named exports, imported by exact name in braces, and at most one default export, imported with any name. Many teams prefer named exports for better refactoring and auto-imports.

**Q4. What is dynamic `import()`?**
A function-like expression that loads a module at runtime and returns a promise of its exports. Bundlers turn it into a separate chunk, which is the basis of lazy loading and code splitting.

**Q5. What problems do circular imports cause?**
One module can run before the module it imports has finished, so the imported values are uninitialised (TDZ errors in ESM, partial `{}` exports in CJS). Restructure so shared code lives in a separate module.

---

## 19. DOM & Events

**Interview priority:** ⭐⭐⭐

### 19.1 Selecting & Updating the DOM Efficiently

**Interview priority:** ⭐⭐

**Explanation**
The **DOM** is the browser's tree of objects for the page. Reading layout values (`offsetHeight`, `getBoundingClientRect`) after writing styles forces the browser to recalculate layout immediately (**layout thrashing**). Batch reads, then writes, and build big changes off-DOM.

```js
document.querySelector('.card');        // first match (CSS selector)
document.querySelectorAll('li');        // static NodeList
document.getElementsByClassName('x');   // live HTMLCollection (updates automatically)

// ❌ Thrashing: read-write-read-write forces layout each time
items.forEach(el => { el.style.width = el.parentNode.offsetWidth / 2 + 'px'; });

// ✅ Read all, then write all
const widths = items.map(el => el.parentNode.offsetWidth);
items.forEach((el, i) => { el.style.width = widths[i] / 2 + 'px'; });

// ✅ Insert many nodes at once
const frag = document.createDocumentFragment();
data.forEach(d => { const li = document.createElement('li'); li.textContent = d; frag.append(li); });
list.append(frag);
```

**Tip:** Use `textContent`, not `innerHTML`, for user data. `innerHTML` can run injected HTML (XSS, [23.1](#231-xss--csrf)).

---

### 19.2 Event Propagation: Capture, Target, Bubble

**Interview priority:** ⭐⭐⭐

**Explanation**
A DOM event travels in three phases:

1. **Capture**: from `window` down to the target's parent.
2. **Target**: at the element that triggered it.
3. **Bubble**: back up from the target to `window`.

Listeners run in the bubble phase by default; pass `{ capture: true }` for the capture phase.

- `e.target`: the element where the event started.
- `e.currentTarget`: the element the listener is attached to.
- `e.stopPropagation()`: stop moving to other elements.
- `e.stopImmediatePropagation()`: also stop other listeners on the same element.
- `e.preventDefault()`: cancel the browser's default action (following a link, submitting a form); doesn't stop propagation.

```js
// <div id="outer"><button id="inner">Click</button></div>
outer.addEventListener('click', () => console.log('outer capture'), { capture: true });
outer.addEventListener('click', () => console.log('outer bubble'));
inner.addEventListener('click', () => console.log('inner'));
// Click → 'outer capture', 'inner', 'outer bubble'

link.addEventListener('click', e => e.preventDefault());

// Useful options
el.addEventListener('scroll', onScroll, { passive: true }); // promise not to preventDefault → smoother scroll
el.addEventListener('click', onFirst, { once: true });      // auto-removed after first call
const ctrl = new AbortController();
el.addEventListener('click', handler, { signal: ctrl.signal });
ctrl.abort();                                               // removes the listener
```

**Scenario:** *"Clicking a button inside a modal also closes the modal."* The click bubbles to the backdrop's handler. Check `if (e.target === e.currentTarget)` in the backdrop handler rather than calling `stopPropagation` everywhere.

**Tip:** Some events don't bubble: `focus`, `blur`, `mouseenter`, `mouseleave`. Use `focusin`/`focusout` for delegation.

---

### 19.3 Event Delegation

**Interview priority:** ⭐⭐⭐

**Explanation**
Instead of a listener on every child, attach **one listener to a common parent** and use `e.target.closest()` to find which child was clicked. Benefits: less memory, works for **elements added later**, simpler cleanup.

```js
// <ul id="todos"><li data-id="1">Buy milk <button class="delete">×</button></li>...</ul>
document.getElementById('todos').addEventListener('click', e => {
  const btn = e.target.closest('.delete');
  if (!btn || !e.currentTarget.contains(btn)) return;
  const id = btn.closest('li').dataset.id;
  removeTodo(id);
});
```

**Scenario:** *"An infinite list of 10,000 rows is slow and new rows don't respond to clicks."* Replace per-row listeners with one delegated listener on the container (and virtualise the list).

**Tip:** React uses delegation itself: it attaches listeners at the root container, not on each element.

---

### 19.4 Custom Events

**Interview priority:** ⭐

```js
const evt = new CustomEvent('cart:add', { detail: { id: 42 }, bubbles: true });
button.dispatchEvent(evt);
document.addEventListener('cart:add', e => console.log(e.detail.id));
```

Useful for decoupled components, web components and micro-frontends talking through the DOM.

---

### 19.5 Interview Questions

**Q1. Explain event bubbling and capturing.** ⭐
An event first travels down from the window to the target (capture), fires on the target, then travels back up to the window (bubble). Listeners run during bubbling by default; `{ capture: true }` runs them on the way down.

**Q2. What is event delegation and why use it?** ⭐
Attaching one listener to a parent and handling events from its children using `e.target`. It uses less memory, works for children added later and makes cleanup easier. It depends on bubbling.

**Q3. `e.target` vs `e.currentTarget`?** ⭐
`target` is the element where the event started (the deepest clicked element). `currentTarget` is the element whose listener is currently running.

**Q4. `stopPropagation` vs `preventDefault`?** ⭐
`stopPropagation` stops the event from reaching other elements. `preventDefault` stops the browser's default behaviour, such as following a link or submitting a form. They're independent.

**Q5. What is layout thrashing?**
Alternating DOM writes and layout reads, which forces the browser to recalculate layout synchronously many times. Batch reads before writes, or use `requestAnimationFrame`.

**Q6. What's the difference between `NodeList` from `querySelectorAll` and `HTMLCollection`?**
`querySelectorAll` returns a static NodeList (a snapshot) that supports `forEach`. `getElementsBy*` returns a live HTMLCollection that updates when the DOM changes and has no `forEach`.

**Q7. How do you remove an event listener?**
Call `removeEventListener` with the same event type, the same function reference and the same capture option. An inline arrow can't be removed because you don't have its reference; use an `AbortController` signal or keep a named reference.

---

## 20. Browser APIs, Storage & Networking

**Interview priority:** ⭐⭐

### 20.1 localStorage vs sessionStorage vs Cookies vs IndexedDB

**Interview priority:** ⭐⭐⭐

**Explanation**

| | localStorage | sessionStorage | Cookies | IndexedDB |
|---|---|---|---|---|
| Capacity | ~5–10 MB | ~5 MB | ~4 KB each | Hundreds of MB+ |
| Lifetime | Until cleared | Until tab closes | Set by `Expires`/`Max-Age` | Until cleared |
| Sent to server | No | No | **Yes, every request** | No |
| API | Sync, strings only | Sync, strings only | `document.cookie` string | Async, structured data |
| JS access | Yes | Yes | Not if `HttpOnly` | Yes |

```js
localStorage.setItem('prefs', JSON.stringify({ theme: 'dark' }));
const prefs = JSON.parse(localStorage.getItem('prefs') ?? '{}');

// Listen for changes made in OTHER tabs
window.addEventListener('storage', e => { if (e.key === 'prefs') applyPrefs(e.newValue); });
```

**Scenario:** *"Where should the auth token go?"* Not in localStorage: any XSS script can read it. Prefer an `HttpOnly; Secure; SameSite=Lax` cookie set by the server, so JavaScript can't read it at all.

**Tip:** localStorage is synchronous and blocks the main thread. Don't put large or frequently written data there.

---

### 20.2 Observers: Intersection, Resize & Mutation

**Interview priority:** ⭐⭐

**Explanation**
Observers replace polling and scroll listeners with efficient browser callbacks.

- **IntersectionObserver**: tells you when an element enters or leaves the viewport. Lazy loading, infinite scroll, analytics impressions.
- **ResizeObserver**: tells you when an element's size changes.
- **MutationObserver**: tells you when DOM nodes or attributes change.

```js
// Infinite scroll with a sentinel element at the bottom of the list
const io = new IntersectionObserver(entries => {
  if (entries[0].isIntersecting) loadNextPage();
}, { rootMargin: '200px' });          // start loading 200px early
io.observe(document.querySelector('#sentinel'));

// Lazy-load images
const imgObserver = new IntersectionObserver((entries, obs) => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    entry.target.src = entry.target.dataset.src;
    obs.unobserve(entry.target);
  });
});
document.querySelectorAll('img[data-src]').forEach(img => imgObserver.observe(img));
```

**Tip:** For simple images, `<img loading="lazy">` is built in.

---

### 20.3 fetch, AbortController & CORS

**Interview priority:** ⭐⭐⭐

**Explanation**

- `fetch` returns a promise that **only rejects on network failure**. HTTP 404 or 500 still resolves, so check `res.ok`.
- `AbortController` cancels a request (and also timers, listeners and streams that accept a `signal`).
- **CORS**: browsers block reading responses from another origin unless the server sends `Access-Control-Allow-Origin`. Non-simple requests (custom headers, JSON `Content-Type`, `PUT`/`DELETE`) trigger an `OPTIONS` **preflight** first. CORS is enforced by the **browser**, configured on the **server**.

```js
async function search(query, signal) {
  const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// Cancel the previous search when a new one starts (prevents race conditions)
let controller;
input.addEventListener('input', async e => {
  controller?.abort();
  controller = new AbortController();
  try {
    render(await search(e.target.value, controller.signal));
  } catch (err) {
    if (err.name !== 'AbortError') showError(err);
  }
});

// Timeout
fetch(url, { signal: AbortSignal.timeout(5000) });
```

**Scenario:** *"Search results sometimes show results for an older query."* Responses arrived out of order. Abort the previous request, or ignore responses whose query isn't the latest.

**Tip:** Sending cookies cross-origin needs `credentials: 'include'` and the server must respond with a specific origin (not `*`) plus `Access-Control-Allow-Credentials: true`.

---

### 20.4 Web Workers & requestAnimationFrame

**Interview priority:** ⭐

**Explanation**
A **Web Worker** runs JavaScript on a separate thread with no DOM access; you talk to it with `postMessage`. Use it for heavy CPU work (parsing large files, image processing). **Service Workers** are a different thing: a network proxy for offline caching and push notifications.

```js
// main.js
const worker = new Worker(new URL('./sum.worker.js', import.meta.url), { type: 'module' });
worker.postMessage(bigArray);
worker.onmessage = e => console.log('sum', e.data);

// sum.worker.js
self.onmessage = e => self.postMessage(e.data.reduce((a, b) => a + b, 0));
```

---

### 20.5 Interview Questions

**Q1. localStorage vs sessionStorage vs cookies?** ⭐
localStorage persists until cleared, sessionStorage lasts for one tab session, and both stay in the browser (~5 MB, strings, synchronous). Cookies are small (~4 KB), sent with every request to their domain, and can be made `HttpOnly` so JavaScript can't read them, which makes them better for auth.

**Q2. Why doesn't `fetch` reject on a 404?** ⭐
`fetch` only rejects when the request can't complete, such as a network error or CORS failure. A 404 is a valid HTTP response, so you must check `res.ok` or `res.status`.

**Q3. What is CORS?** ⭐
A browser security rule that blocks a page from reading responses from another origin unless the server allows it with `Access-Control-Allow-*` headers. Non-simple requests send an `OPTIONS` preflight first. It's enforced by the browser and configured on the server; curl and servers ignore it.

**Q4. How do you cancel a fetch request?**
Create an `AbortController`, pass `controller.signal` to `fetch`, and call `controller.abort()`. The fetch rejects with an `AbortError`. `AbortSignal.timeout(ms)` gives a ready-made timeout signal.

**Q5. How would you implement infinite scroll?**
Put a sentinel element after the list and watch it with an `IntersectionObserver` (with a `rootMargin` to load early). When it intersects, load the next page; guard against duplicate loads and stop when there's no more data. Virtualise very long lists.

**Q6. Web Worker vs Service Worker?**
A Web Worker is a background thread for CPU-heavy work, tied to the page. A Service Worker is an event-driven proxy between the page and the network, used for offline caching, background sync and push, and it outlives the page.

---

## 21. Memory Management & Garbage Collection

**Interview priority:** ⭐⭐

### 21.1 How Garbage Collection Works

**Interview priority:** ⭐⭐

**Explanation**
JavaScript frees memory automatically. Modern engines use **mark-and-sweep**: starting from **roots** (global object, the current call stack, active closures), the GC marks everything reachable and frees the rest. **Reachability**, not reference counting, decides what's kept, so circular references between unreachable objects are collected fine.

V8 splits the heap into **generations**: a small young generation collected often (most objects die young), and an old generation collected less often with incremental and concurrent marking to avoid long pauses.

- **Stack**: primitives and references for the current function calls; freed automatically when functions return.
- **Heap**: objects, arrays, closures; managed by the GC.

```js
let user = { name: 'Ana' };
let admin = user;
user = null;        // object still reachable through `admin`
admin = null;       // now unreachable → collectable

function cycle() {
  const a = {}, b = {};
  a.b = b; b.a = a; // cycle, but unreachable after return → collected
}
```

---

### 21.2 Common Memory Leaks

**Interview priority:** ⭐⭐⭐

**Explanation**
A leak in a garbage-collected language is **memory that is still reachable but no longer needed**. The usual causes:

| Cause | Example | Fix |
|---|---|---|
| Forgotten timers | `setInterval` referencing a component's data | `clearInterval` on cleanup |
| Event listeners never removed | `window.addEventListener('resize', ...)` on each mount | `removeEventListener` / `AbortController` |
| Detached DOM nodes | Removed element still referenced in a JS array or Map | Drop the reference; use `WeakMap` |
| Closures holding big data | Long-lived callback captures a large object | Capture only what's needed |
| Unbounded caches | Map that only grows | LRU limit, `WeakMap`, TTL |
| Accidental globals | Assigning to an undeclared variable (sloppy mode) | Strict mode, modules |
| Pending subscriptions | WebSocket / store subscription never closed | Unsubscribe on teardown |

```js
// ❌ Leak: a new listener on every open, never removed
function openWidget() {
  const data = loadHugeData();
  window.addEventListener('resize', () => layout(data));
}

// ✅ Cleanup with AbortController
function openWidget2() {
  const data = loadHugeData();
  const ctrl = new AbortController();
  window.addEventListener('resize', () => layout(data), { signal: ctrl.signal });
  const id = setInterval(() => poll(data), 5000);
  return () => { ctrl.abort(); clearInterval(id); };   // call on close
}
```

**Scenario:** *"A single-page app gets slower the longer it's open."* Take Chrome DevTools **heap snapshots** before and after repeating an action (open/close a modal several times), compare them, look for growing object counts and "Detached" DOM nodes, and follow the **Retainers** path to see what's holding them.

**Tip:** "Every setup needs a teardown" is the one-line summary interviewers want.

---

### 21.3 Interview Questions

**Q1. How does garbage collection work in JavaScript?** ⭐
Mark-and-sweep: from roots like the global object and the call stack, the GC marks all reachable objects and frees everything else. V8 adds generational collection, so short-lived objects are cleaned up quickly and cheaply.

**Q2. What are common causes of memory leaks?** ⭐
Intervals and listeners that are never removed, detached DOM nodes still referenced from JavaScript, closures that keep large data alive, caches that only grow, accidental globals, and subscriptions that are never closed.

**Q3. Can circular references cause leaks?**
Not in modern engines. Mark-and-sweep frees any group of objects that can't be reached from the roots, even if they reference each other. (Old IE's reference counting with DOM objects did leak.)

**Q4. How do you find a memory leak?**
Use the DevTools Memory panel: take a heap snapshot, repeat the suspected action several times, take another, and compare. Look for growing counts and detached nodes, then follow the retainer chain to the code holding the reference. The Performance panel's memory graph shows whether the heap keeps growing.

**Q5. How do WeakMap and WeakRef help with memory?**
A WeakMap holds its keys weakly, so metadata attached to an object disappears when the object does. `WeakRef` lets you reference an object without keeping it alive, for caches; you must check whether it's still there each time.

---

## 22. Design Patterns in JavaScript

**Interview priority:** ⭐

### 22.1 Module, Singleton, Factory & Observer

**Interview priority:** ⭐

**Explanation**

- **Module**: hide private state, expose a public API (closures or ES modules).
- **Singleton**: one shared instance. ES modules are singletons by nature: a module runs once and every importer gets the same exports.
- **Factory**: a function that creates objects so callers don't need `new` or to know the concrete type.
- **Observer / Pub-Sub**: subjects notify subscribers of changes. DOM events, Redux `subscribe` and RxJS are all this pattern.

```js
// Singleton via ES module
// logger.js
class Logger { log(m) { console.log(`[app] ${m}`); } }
export default new Logger();   // every import shares this instance

// Factory
function createShape(type, size) {
  const shapes = {
    circle: () => ({ type, area: () => Math.PI * size ** 2 }),
    square: () => ({ type, area: () => size * size }),
  };
  if (!shapes[type]) throw new Error(`Unknown shape ${type}`);
  return shapes[type]();
}

// Observer
function createStore(initial) {
  let state = initial;
  const listeners = new Set();
  return {
    getState: () => state,
    setState(update) {
      state = { ...state, ...update };
      listeners.forEach(fn => fn(state));
    },
    subscribe(fn) { listeners.add(fn); return () => listeners.delete(fn); },
  };
}
```

**Tip:** The observer store above is essentially how Zustand works, and it's the shape React's `useSyncExternalStore` expects.

---

### 22.2 Interview Questions

**Q1. What is the module pattern?**
Using a closure (historically an IIFE) to keep variables private and returning only a public API. ES modules give the same encapsulation natively: anything not exported is private.

**Q2. How do you implement a singleton in JavaScript?**
Export an instance from an ES module; modules run once and are cached, so every import gets the same object. Alternatively, a class with a static `getInstance` that creates the instance on first call.

**Q3. Observer vs Pub/Sub?**
In Observer, subscribers register directly with the subject. In Pub/Sub, publishers and subscribers don't know each other and communicate through a channel or broker (an event bus). Pub/Sub is more decoupled.

**Q4. Implement an EventEmitter.** ⭐
Keep a `Map` of event name → set of listeners; `on` adds, `off` removes, `emit` calls each listener with the arguments, `once` wraps the listener so it removes itself. See [25.7](#257-eventemitter).

**Q5. When would you use a factory instead of a class?**
When the exact type depends on input, when you want to hide construction details, or when you'd rather compose behaviour from closures than use `this` and inheritance.

---

## 23. Security Basics

**Interview priority:** ⭐

### 23.1 XSS & CSRF

**Interview priority:** ⭐⭐

**Explanation**

- **XSS (Cross-Site Scripting)**: an attacker gets their script to run on your page, usually through unescaped user input in `innerHTML`, `eval`, `href="javascript:..."` or third-party scripts. It can steal tokens, read the page and act as the user.
- **CSRF (Cross-Site Request Forgery)**: another site makes the user's browser send a request to your site with the user's cookies attached.

```js
// ❌ XSS
comment.innerHTML = userInput;                 // '<img src=x onerror=stealCookies()>'
// ✅
comment.textContent = userInput;
// ✅ If HTML is required, sanitise it
comment.innerHTML = DOMPurify.sanitize(userInput);

// ❌ Never
eval(userInput); new Function(userInput); setTimeout(userInputString);
```

**Defences:**

- XSS: escape output (frameworks do this by default), sanitise any HTML, a **Content Security Policy** header, `HttpOnly` cookies so scripts can't read session tokens.
- CSRF: `SameSite=Lax/Strict` cookies, CSRF tokens on state-changing requests, check `Origin` headers.

---

### 23.2 Interview Questions

**Q1. What is XSS and how do you prevent it?** ⭐
Injected scripts running in your page. Prevent it by never inserting untrusted HTML (`textContent` instead of `innerHTML`), sanitising HTML when it's needed, avoiding `eval`, setting a strict Content Security Policy, and keeping tokens in `HttpOnly` cookies.

**Q2. What is CSRF and how do you prevent it?**
A malicious site triggers a request to your site, and the browser attaches the user's cookies. Prevent it with `SameSite` cookies, CSRF tokens on state-changing requests, and checking the `Origin` header.

**Q3. Why is `eval` dangerous?**
It runs any string as code with access to the current scope, so user-controlled input becomes code execution. It also blocks engine optimisations and is forbidden by most Content Security Policies.

**Q4. Is it safe to store JWTs in localStorage?**
It's convenient but any XSS can read it. An `HttpOnly`, `Secure`, `SameSite` cookie can't be read by scripts, so it's safer; then protect against CSRF.

**Q5. What is prototype pollution?**
An attacker adds properties to `Object.prototype` through keys like `__proto__` in merged JSON, which affects every object in the app. Block those keys during merges, use `Object.create(null)` or `Map`, and validate input. See [8.4](#84-extending-built-ins--prototype-pollution).

---

## 24. Functional Patterns: Currying, Compose, Debounce & Throttle

**Interview priority:** ⭐⭐⭐

### 24.1 Currying

**Interview priority:** ⭐⭐⭐

**Explanation**
**Currying** turns `f(a, b, c)` into `f(a)(b)(c)`: each call takes some arguments and returns a function waiting for the rest. It relies on closures to remember earlier arguments. It's useful for building specialised functions from general ones.

```js
// Generic curry using fn.length (number of declared parameters)
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) return fn.apply(this, args);
    return (...more) => curried.apply(this, [...args, ...more]);
  };
}

const add3 = (a, b, c) => a + b + c;
const c = curry(add3);
c(1)(2)(3);   // 6
c(1, 2)(3);   // 6
c(1)(2, 3);   // 6

// Practical: build specialised helpers
const log = curry((level, module, msg) => console.log(`[${level}] ${module}: ${msg}`));
const errorInAuth = log('ERROR')('auth');
errorInAuth('token expired');
```

**Infinite currying** (popular variant): `sum(1)(2)(3)()` → 6.

```js
const sum = a => b => (b === undefined ? a : sum(a + b));
sum(1)(2)(3)(); // 6
```

**Tip:** Currying (one argument at a time) and **partial application** (fix some arguments now, e.g. `fn.bind(null, 1)`) are related but not the same. Mention the difference.

---

### 24.2 Compose & Pipe

**Interview priority:** ⭐⭐

**Explanation**
**Composition** builds a function from smaller ones. `compose` runs right-to-left (like math `f(g(x))`), `pipe` runs left-to-right (reads like steps).

```js
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

const trim = s => s.trim();
const lower = s => s.toLowerCase();
const slugify = s => s.replace(/\s+/g, '-');

const toSlug = pipe(trim, lower, slugify);
toSlug('  Hello World  '); // 'hello-world'

// Async pipe
const pipeAsync = (...fns) => x => fns.reduce((p, fn) => p.then(fn), Promise.resolve(x));
```

---

### 24.3 Debounce

**Interview priority:** ⭐⭐⭐

**Explanation**
**Debounce** waits until calls **stop** for `delay` ms, then runs once with the latest arguments. Each new call resets the timer. Use for search-as-you-type, auto-save, window-resize handlers that do heavy work.

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);  // keep `this` and args
  };
}

const onSearch = debounce(q => fetchResults(q), 300);
input.addEventListener('input', e => onSearch(e.target.value));
```

**Senior version: leading edge, cancel and flush**

```js
function debounceAdvanced(fn, delay, { leading = false } = {}) {
  let timer, lastArgs, lastThis;
  function debounced(...args) {
    lastArgs = args; lastThis = this;
    const callNow = leading && !timer;
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (!leading) fn.apply(lastThis, lastArgs);
    }, delay);
    if (callNow) fn.apply(this, args);
  }
  debounced.cancel = () => { clearTimeout(timer); timer = null; };
  debounced.flush = () => { if (timer) { debounced.cancel(); fn.apply(lastThis, lastArgs); } };
  return debounced;
}
```

**Scenario:** *"Auto-save fires 20 API calls while the user types a sentence."* Debounce the save by ~1 s, and `flush` it on blur or before navigation so the last change isn't lost.

---

### 24.4 Throttle

**Interview priority:** ⭐⭐⭐

**Explanation**
**Throttle** runs at most **once every `interval` ms**, no matter how often it's called. Use it for scroll position tracking, mouse move, drag, and rate-limiting button clicks.

| | Debounce | Throttle |
|---|---|---|
| Runs | Once, after calls stop | Regularly, during continuous calls |
| Good for | Search input, auto-save, resize-end | Scroll, mousemove, analytics pings |
| Analogy | Lift door waits until people stop entering | A tap that drips at a fixed rate |

```js
// Timestamp version (runs on the leading edge)
function throttle(fn, interval) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) {
      last = now;
      fn.apply(this, args);
    }
  };
}

// Version that also runs the final call (leading + trailing)
function throttleTrailing(fn, interval) {
  let last = 0, timer = null, lastArgs, lastThis;
  return function (...args) {
    lastArgs = args; lastThis = this;
    const remaining = interval - (Date.now() - last);
    if (remaining <= 0) {
      clearTimeout(timer); timer = null;
      last = Date.now();
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        last = Date.now(); timer = null;
        fn.apply(lastThis, lastArgs);
      }, remaining);
    }
  };
}

window.addEventListener('scroll', throttle(updateProgressBar, 100), { passive: true });
```

**Tip:** For visual updates tied to scrolling, throttling with `requestAnimationFrame` (one update per frame) is often better than a fixed interval.

---

### 24.5 Interview Questions

**Q1. What's the difference between debounce and throttle?** ⭐
Debounce delays the call until events stop for a set time, then runs once. Throttle runs at most once per interval while events continue. Search input → debounce; scroll tracking → throttle.

**Q2. Implement debounce.** ⭐
Keep a timer in a closure. On every call, clear the existing timer and start a new one that calls the function with the latest `this` and arguments after the delay. (See [24.3](#243-debounce).)

**Q3. Implement throttle.** ⭐
Store the time of the last run in a closure. On each call, run only if `interval` ms have passed since then. Add a trailing timer if the last call must not be lost. (See [24.4](#244-throttle).)

**Q4. What is currying? Implement `curry`.** ⭐
Transforming a function of many arguments into a chain of functions each taking some of them. Implementation: collect arguments in a closure and call the original once `args.length >= fn.length`; otherwise return a function that collects more.

**Q5. Implement `sum(1)(2)(3)()`.**
Return a function that, when called with a value, returns `sum(total + value)`, and when called with no argument returns the total: `const sum = a => b => b === undefined ? a : sum(a + b)`.

**Q6. Currying vs partial application?**
Currying always returns unary functions until all arguments are collected. Partial application fixes some arguments and returns a function expecting the rest in one call, like `fn.bind(null, a)`.

**Q7. What's `compose` vs `pipe`?**
Both combine functions into one. `compose(f, g)(x)` is `f(g(x))`, right to left. `pipe(f, g)(x)` is `g(f(x))`, left to right, which often reads more naturally as a sequence of steps.

---

## 25. Polyfills & Implement-It Questions

**Interview priority:** ⭐⭐⭐

These come up constantly in frontend rounds. Interviewers check: correct behaviour, edge cases (empty input, `this`, sparse arrays, errors) and whether you can explain each line.

### 25.1 map, filter & reduce Polyfills

**Interview priority:** ⭐⭐⭐

```js
Array.prototype.myMap = function (callback, thisArg) {
  if (typeof callback !== 'function') throw new TypeError(`${callback} is not a function`);
  const result = new Array(this.length);
  for (let i = 0; i < this.length; i++) {
    if (i in this) result[i] = callback.call(thisArg, this[i], i, this); // skip holes
  }
  return result;
};

Array.prototype.myFilter = function (callback, thisArg) {
  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this && callback.call(thisArg, this[i], i, this)) result.push(this[i]);
  }
  return result;
};

Array.prototype.myReduce = function (callback, initialValue) {
  let i = 0;
  let acc = initialValue;
  if (arguments.length < 2) {                         // no initial value
    while (i < this.length && !(i in this)) i++;      // find first real element
    if (i >= this.length) throw new TypeError('Reduce of empty array with no initial value');
    acc = this[i++];
  }
  for (; i < this.length; i++) {
    if (i in this) acc = callback(acc, this[i], i, this);
  }
  return acc;
};
```

**Tip:** Points to mention: the callback gets `(item, index, array)`; `thisArg`; holes in sparse arrays are skipped; `reduce` throws on an empty array with no initial value. Use `arguments.length` (not `initialValue === undefined`) because `undefined` is a valid initial value.

---

### 25.2 call, apply & bind Polyfills

**Interview priority:** ⭐⭐⭐

See [6.3](#63-call-apply--bind) for `myBind` and `myCall`. `apply` is the same as `call` with an array:

```js
Function.prototype.myApply = function (context = globalThis, args = []) {
  const key = Symbol('fn');
  context = Object(context);
  context[key] = this;
  const result = context[key](...args);
  delete context[key];
  return result;
};
```

---

### 25.3 Promise.all, allSettled & race Polyfills

**Interview priority:** ⭐⭐⭐

```js
Promise.myAll = function (iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const results = new Array(items.length);
    let done = 0;
    if (items.length === 0) return resolve([]);
    items.forEach((item, i) => {
      Promise.resolve(item).then(value => {   // handles non-promise values too
        results[i] = value;                   // keep input order
        if (++done === items.length) resolve(results);
      }, reject);                             // first rejection wins
    });
  });
};

Promise.myAllSettled = function (iterable) {
  return Promise.myAll(Array.from(iterable, p =>
    Promise.resolve(p).then(
      value => ({ status: 'fulfilled', value }),
      reason => ({ status: 'rejected', reason }),
    )));
};

Promise.myRace = function (iterable) {
  return new Promise((resolve, reject) => {
    for (const item of iterable) Promise.resolve(item).then(resolve, reject);
  });
};

Promise.myAny = function (iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const errors = new Array(items.length);
    let rejected = 0;
    if (items.length === 0) return reject(new AggregateError([], 'All promises were rejected'));
    items.forEach((item, i) => Promise.resolve(item).then(resolve, err => {
      errors[i] = err;
      if (++rejected === items.length) reject(new AggregateError(errors, 'All promises were rejected'));
    }));
  });
};
```

**Tip:** The two classic mistakes: pushing results (breaks order) and checking `results.length` to know when you're done (`results[5] = x` makes length 6 even if 0–4 are empty). Use a counter.

---

### 25.4 Retry with Backoff & Promise Pool

**Interview priority:** ⭐⭐

```js
async function retry(fn, { retries = 3, baseDelay = 300 } = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt >= retries) throw err;
      const delay = baseDelay * 2 ** attempt + Math.random() * 100; // exponential + jitter
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

await retry(() => fetchJSON('/api/report'), { retries: 4 });
```

The **promise pool** (limit concurrency) is in [16.2](#162-sequential-vs-parallel).

**Tip:** Only retry errors that might succeed next time (network errors, 429, 5xx), not 400/401/404. Jitter stops many clients retrying at the same moment.

---

### 25.5 Flatten an Array

**Interview priority:** ⭐⭐⭐

```js
// Recursive, with depth
function flatten(arr, depth = Infinity) {
  return depth < 1
    ? arr.slice()
    : arr.reduce((acc, item) =>
        Array.isArray(item) ? acc.concat(flatten(item, depth - 1)) : acc.concat([item]), []);
}

// Iterative with a stack (no recursion limit)
function flattenIter(arr) {
  const stack = [...arr], out = [];
  while (stack.length) {
    const item = stack.pop();
    if (Array.isArray(item)) stack.push(...item);
    else out.push(item);
  }
  return out.reverse();
}

flatten([1, [2, [3, [4]]]], 1); // [1, 2, [3, [4]]]
flatten([1, [2, [3, [4]]]]);    // [1, 2, 3, 4]
```

---

### 25.6 Deep Equal, Flatten Object & Get by Path

**Interview priority:** ⭐⭐

```js
function deepEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (typeof a !== 'object' || typeof b !== 'object' || a === null || b === null) return false;
  if (Array.isArray(a) !== Array.isArray(b)) return false;
  const keysA = Object.keys(a), keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every(k => Object.hasOwn(b, k) && deepEqual(a[k], b[k]));
}

// { a: { b: 1, c: { d: 2 } } } → { 'a.b': 1, 'a.c.d': 2 }
function flattenObject(obj, prefix = '', out = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const path = prefix ? `${prefix}.${key}` : key;
    if (value && typeof value === 'object' && !Array.isArray(value)) flattenObject(value, path, out);
    else out[path] = value;
  }
  return out;
}

// get(obj, 'a.b[0].c', default) like lodash.get
function get(obj, path, defaultValue) {
  const keys = Array.isArray(path) ? path : path.replace(/\[(\w+)\]/g, '.$1').split('.').filter(Boolean);
  let result = obj;
  for (const key of keys) {
    result = result?.[key];
    if (result === undefined) return defaultValue;
  }
  return result;
}
```

---

### 25.7 EventEmitter

**Interview priority:** ⭐⭐⭐

```js
class EventEmitter {
  #events = new Map();

  on(event, listener) {
    if (!this.#events.has(event)) this.#events.set(event, new Set());
    this.#events.get(event).add(listener);
    return () => this.off(event, listener);          // convenient unsubscribe
  }

  off(event, listener) {
    this.#events.get(event)?.delete(listener);
  }

  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener(...args);
    };
    return this.on(event, wrapper);
  }

  emit(event, ...args) {
    const listeners = this.#events.get(event);
    if (!listeners) return false;
    [...listeners].forEach(fn => fn(...args));        // copy: listeners may unsubscribe during emit
    return true;
  }
}

const bus = new EventEmitter();
const unsubscribe = bus.on('login', user => console.log('hi', user));
bus.emit('login', 'Ana');
unsubscribe();
```

---

### 25.8 Memoize, Sleep & Simple LRU Cache

**Interview priority:** ⭐⭐

```js
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

// LRU cache: Map keeps insertion order, so the first key is the least recently used
class LRUCache {
  constructor(capacity) { this.capacity = capacity; this.map = new Map(); }
  get(key) {
    if (!this.map.has(key)) return -1;
    const value = this.map.get(key);
    this.map.delete(key);           // move to "most recent" end
    this.map.set(key, value);
    return value;
  }
  put(key, value) {
    this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) this.map.delete(this.map.keys().next().value);
  }
}
```

`memoize` and `once` are in [5.2](#52-practical-uses-data-privacy-factories-memoization-once).

---

### 25.9 Interview Questions

**Q1. Implement `Array.prototype.map`.** ⭐
Loop over the indexes, call the callback with `(item, index, array)` and `thisArg`, store each result at the same index in a new array, skip holes, and return the new array. Validate that the callback is a function.

**Q2. Implement `Promise.all`.** ⭐
Return a new promise, wrap each input in `Promise.resolve`, store each value at its original index, count completions and resolve when the count equals the input length; reject on the first rejection; resolve `[]` for empty input.

**Q3. Implement a deep clone that handles circular references.** ⭐
Recursive copy with a `WeakMap` from original → copy. Before copying an object, check the map; after creating the empty copy, register it before recursing into children. See [7.3](#73-shallow-vs-deep-copy).

**Q4. Implement an EventEmitter with `on`, `off`, `emit`, `once`.** ⭐
A `Map` of event → `Set` of listeners. `once` registers a wrapper that removes itself before calling the original. Copy the listener set before emitting so listeners can unsubscribe safely.

**Q5. Implement a retry with exponential backoff.**
Loop: try the function; on failure, if attempts remain, wait `base * 2^attempt` plus random jitter and try again; otherwise rethrow. Only retry errors that can recover.

**Q6. Implement an LRU cache.**
Use a `Map`, which keeps insertion order. On `get`, delete and re-insert to mark it recently used. On `put`, insert, and if over capacity delete the first key (`map.keys().next().value`). Both operations are O(1).

**Q7. Implement `flatten` without `Array.prototype.flat`.**
Recursively reduce: if an item is an array (and depth remains), concat its flattened version, otherwise concat the item. An iterative version with an explicit stack avoids recursion limits.

---

## 26. Output-Based (Predict the Output) Questions

**Interview priority:** ⭐⭐⭐

These test everything above at once. Work through them line by line: sync code first, then microtasks, then macrotasks; check hoisting and `this` at the call site.

### 26.1 Hoisting & Scope Puzzles

**Interview priority:** ⭐⭐⭐

```js
// 1
var x = 1;
function f() {
  console.log(x);  // undefined: local `var x` is hoisted inside f
  var x = 2;
}
f();

// 2
console.log(foo());          // 'declaration'
function foo() { return 'declaration'; }
var foo = function () { return 'expression'; };
console.log(foo());          // 'expression' (the assignment ran)

// 3
let a = 1;
{
  // console.log(a);         // ReferenceError: TDZ of the inner `a`
  let a = 2;
}

// 4
function outer() {
  return inner();
  function inner() { return 'ok'; }   // hoisted, so reachable even after return
}
outer(); // 'ok'
```

---

### 26.2 Closures & `this` Puzzles

**Interview priority:** ⭐⭐⭐

Assume the code runs in an ES module (strict mode, top-level `this` is `undefined`).

```js
// 1
const obj = {
  name: 'obj',
  regular() { return this.name; },
  arrow: () => this?.name,
  nested() {
    return [function () { return this?.name; }(), (() => this.name)()];
  },
};
obj.regular();   // 'obj'
obj.arrow();     // undefined: arrow uses module/global `this`
obj.nested();    // [undefined, 'obj']: inner regular fn is a plain call (strict mode)

// 2
const counter = {
  count: 0,
  inc() { this.count++; return this; },
};
counter.inc().inc().count; // 2 (method chaining: each returns `this`)

// 3
function make() {
  const fns = [];
  for (var i = 0; i < 3; i++) fns.push(() => i);
  return fns.map(f => f());
}
make(); // [3, 3, 3]

// 4
const user = { name: 'Ana', greet() { return `Hi ${this.name}`; } };
const greet = user.greet;
// greet();               // TypeError in strict mode (this is undefined) / 'Hi ' + window.name in sloppy
greet.call({ name: 'Bo' }); // 'Hi Bo'
```

---

### 26.3 Event Loop Puzzles

**Interview priority:** ⭐⭐⭐

```js
// 1
console.log('start');
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
console.log('end');
// start, end, promise, timeout

// 2
console.log(1);
new Promise(resolve => {
  console.log(2);              // executor runs synchronously
  resolve();
  console.log(3);              // still runs: resolve doesn't stop the function
}).then(() => console.log(4));
console.log(5);
// 1, 2, 3, 5, 4

// 3
async function a1() {
  console.log('a1 start');
  await a2();
  console.log('a1 end');       // microtask after a2 completes
}
async function a2() { console.log('a2'); }
console.log('script start');
setTimeout(() => console.log('timeout'), 0);
a1();
Promise.resolve().then(() => console.log('p1'));
console.log('script end');
// script start, a1 start, a2, script end, a1 end, p1, timeout

// 4
setTimeout(() => console.log('t1'), 0);
setTimeout(() => {
  console.log('t2');
  Promise.resolve().then(() => console.log('p inside t2'));
}, 0);
setTimeout(() => console.log('t3'), 0);
// t1, t2, p inside t2, t3: microtasks drain after EACH macrotask

// 5
Promise.resolve(1)
  .then(x => { throw new Error('boom'); })
  .then(() => console.log('skipped'))
  .catch(e => { console.log('caught', e.message); return 2; })
  .then(v => console.log('after catch', v));
// caught boom, after catch 2
```

---

### 26.4 Coercion & Object Puzzles

**Interview priority:** ⭐⭐

```js
console.log([] + []);            // ''
console.log([] + {});            // '[object Object]'
console.log(1 + '1' - 1);        // 10  ('11' - 1)
console.log('5' * '2');          // 10
console.log(true + true);        // 2
console.log(null + 1);           // 1
console.log(undefined + 1);      // NaN
console.log(typeof typeof 1);    // 'string'
console.log([1, 2, 3] == '1,2,3'); // true
console.log(0.1 + 0.2 === 0.3);  // false

const a = {}, b = { key: 'b' }, c = { key: 'c' };
a[b] = 123; a[c] = 456;
console.log(a[b]);               // 456: both keys became '[object Object]'

const arr = [1, 2, 3];
arr[10] = 11;
console.log(arr.length);         // 11 (holes in between)

const o1 = { x: 1 };
const o2 = o1;
o2.x = 2;
console.log(o1.x);               // 2
```

---

### 26.5 Interview Questions

**Q1. What's the output, and why?** ⭐
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 1000);
```
`3 3 3` after one second. One shared `var i`; the loop finishes before any callback runs. With `let`: `0 1 2`.

**Q2. Order these logs: sync, `setTimeout`, `Promise.then`, `queueMicrotask`.** ⭐
Synchronous logs first, then `Promise.then` and `queueMicrotask` in the order they were queued (both microtasks), then `setTimeout`.

**Q3. Output?** ⭐
```js
const p = new Promise(r => { console.log('A'); r('B'); });
p.then(console.log);
console.log('C');
```
`A C B`. The executor runs synchronously; `.then` runs as a microtask after the sync code.

**Q4. Output?**
```js
console.log(typeof NaN, typeof null, typeof [], typeof function () {});
```
`number object object function`.

**Q5. Output?**
```js
function Foo() { this.a = 1; return { a: 2 }; }
console.log(new Foo().a);
```
`2`. A constructor that returns an object replaces the newly created `this` object.

**Q6. Output?**
```js
const x = { a: 1 };
const y = Object.freeze(x);
y.a = 2;
console.log(x.a, x === y);
```
`1 true`. `freeze` freezes and returns the **same** object, so the assignment is ignored (or throws in strict mode).

**Q7. Output?**
```js
console.log([1, 2, 3].map(parseInt));
```
`[1, NaN, NaN]`. `map` passes `(value, index)`, so it calls `parseInt('1', 0)` → 1, `parseInt('2', 1)` → NaN (radix 1 is invalid), `parseInt('3', 2)` → NaN (3 isn't a binary digit).

---

## Revision Cheat Sheet

| § | Topic | One-line takeaway |
|---|---|---|
| [1](#1-data-types--values) | Data types | 7 primitives + object; `typeof null === 'object'`; primitives copied by value, objects by reference |
| [2](#2-variables-scope--hoisting) | Scope & hoisting | `const` > `let` > never `var`; lexical scope; `let`/`const` hoisted into the TDZ |
| [3](#3-type-coercion--equality) | Coercion | Use `===`; 8 falsy values; `??` for defaults; `x == null` is the one `==` idiom |
| [4](#4-functions) | Functions | First-class values; arrows have no `this`/`arguments`; pure functions are predictable |
| [5](#5-closures) | Closures | Function + its outer variables; private state, memoize, once; `var` loop bug |
| [6](#6-the-this-keyword-call-apply--bind) | `this` | Decided by call site: `new` > explicit > implicit > default; arrows use outer `this` |
| [7](#7-objects-in-depth) | Objects | Spread is shallow; `structuredClone` is deep; `freeze` is shallow |
| [8](#8-prototypes--inheritance) | Prototypes | Lookups walk `[[Prototype]]`; `new` = create, link, call, return |
| [9](#9-classes) | Classes | Sugar over prototypes; `super()` before `this`; `#private` is real privacy |
| [10](#10-arrays--array-methods) | Arrays | `map`/`filter`/`reduce`; `sort` mutates and compares strings; `toSorted` is safe |
| [11](#11-modern-syntax-es6-to-es2025) | Modern syntax | Destructuring, spread/rest, `?.`, `??`, `Object.groupBy`, `Set` methods |
| [12](#12-map-set-weakmap--weakset) | Map/Set | Map for any-type keys; Set for uniqueness; Weak versions don't block GC |
| [13](#13-iterators--generators) | Iterators | `Symbol.iterator` powers `for...of` and spread; generators pause at `yield` |
| [14](#14-the-event-loop) | Event loop | Sync → ALL microtasks → ONE macrotask → render → repeat |
| [15](#15-callbacks--promises) | Promises | Executor is sync; `.then` returns a new promise; `all` fails fast, `allSettled` never rejects |
| [16](#16-asyncawait) | async/await | Always returns a promise; `Promise.all` for parallel; no `await` in `forEach` |
| [17](#17-error-handling) | Errors | `try/catch` misses later callbacks; extend `Error` with `cause`; global handlers for logging |
| [18](#18-modules) | Modules | ESM: static, live bindings, tree-shakable; CJS: runtime, copies |
| [19](#19-dom--events) | DOM & events | Capture → target → bubble; delegate to the parent; batch reads before writes |
| [20](#20-browser-apis-storage--networking) | Browser APIs | `HttpOnly` cookies for auth; `fetch` needs `res.ok`; `AbortController` cancels; CORS is browser-enforced |
| [21](#21-memory-management--garbage-collection) | Memory | Mark-and-sweep by reachability; every setup needs a teardown |
| [22](#22-design-patterns-in-javascript) | Patterns | ES modules are singletons; observer = subscribe/notify |
| [23](#23-security-basics) | Security | `textContent` not `innerHTML`; no `eval`; CSP; `SameSite` cookies |
| [24](#24-functional-patterns-currying-compose-debounce--throttle) | Functional | Debounce = after quiet; throttle = at most once per interval; curry via `fn.length` |
| [25](#25-polyfills--implement-it-questions) | Polyfills | Handle `this`, index order, empty input, holes and errors |
| [26](#26-output-based-predict-the-output-questions) | Output questions | Hoisting → `this` call site → sync → microtasks → macrotasks |

---

## Commonly Confused Pairs

| Pair | The difference in one line |
|---|---|
| `==` vs `===` | Converts types first vs no conversion |
| `null` vs `undefined` | Deliberately empty vs never assigned |
| `var` vs `let` | Function scope, initialised to `undefined` vs block scope, TDZ |
| Declaration vs expression | Hoisted with body vs follows its variable's hoisting |
| Arrow vs regular function | Outer `this`, no `arguments`/`new` vs call-site `this` |
| `call` vs `apply` vs `bind` | Args listed vs args array vs returns a new bound function |
| `__proto__` vs `prototype` | Every object's link vs a function's object for future instances |
| Shallow vs deep copy | Top level only vs every level |
| `freeze` vs `seal` | Nothing can change vs values can change, shape can't |
| `map` vs `forEach` | Returns a new array vs returns `undefined` |
| `slice` vs `splice` | Copy, no mutation vs removes/inserts in place |
| `for...in` vs `for...of` | Keys (incl. inherited) vs values of an iterable |
| Map vs Object | Any key, ordered, sized vs string/symbol keys, prototype keys |
| Map vs WeakMap | Strong keys, iterable vs weak object keys, not iterable |
| Microtask vs macrotask | Promises, all drained vs timers/events, one per loop turn |
| `Promise.all` vs `allSettled` | Fails fast vs waits for every result |
| `Promise.race` vs `any` | First to settle vs first to fulfil |
| Debounce vs throttle | Once after events stop vs at most once per interval |
| CommonJS vs ESM | Runtime `require`, copies vs static `import`, live bindings |
| `e.target` vs `e.currentTarget` | Where the event started vs whose listener is running |
| `stopPropagation` vs `preventDefault` | Stops travel through the DOM vs cancels the browser's default action |
| localStorage vs cookies | Stays in the browser, ~5 MB vs sent with requests, ~4 KB, can be `HttpOnly` |
| Web Worker vs Service Worker | Background CPU thread vs network proxy for offline/push |

---

> **Final tip:** For every topic, practise saying the **one-paragraph explanation out loud**, then **write the code from memory** (closures, `bind`, debounce, `Promise.all`, deep clone), then **predict the output** of a few event-loop puzzles. Most JavaScript rounds are exactly those three things.
