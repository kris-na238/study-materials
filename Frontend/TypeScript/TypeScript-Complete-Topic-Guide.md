# TypeScript Interview — Complete Topic Guide

> Every major TypeScript interview topic with an interview-friendly explanation, code, and a scenario-based example. Topics are ordered so each one builds on the ones before it: basic types → object types → narrowing → generics → type operators → utility, mapped and conditional types → classes, modules and config → real-world patterns and type challenges.
>
> Assumes you know JavaScript well. See the [JavaScript guide](../Javascript/JavaScript-Complete-Topic-Guide.md) for the runtime side.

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

**Part A: Foundations**

1. [What TypeScript Is & How It Works](#1-what-typescript-is--how-it-works) ⭐⭐⭐
2. [Basic Types](#2-basic-types) ⭐⭐⭐
3. [any, unknown, never & void](#3-any-unknown-never--void) ⭐⭐⭐
4. [Type Inference, Literal Types & Widening](#4-type-inference-literal-types--widening) ⭐⭐
5. [Object Types: Interfaces vs Type Aliases](#5-object-types-interfaces-vs-type-aliases) ⭐⭐⭐

**Part B: Combining & Narrowing Types**

6. [Union & Intersection Types](#6-union--intersection-types) ⭐⭐⭐
7. [Type Narrowing & Type Guards](#7-type-narrowing--type-guards) ⭐⭐⭐
8. [Functions in TypeScript](#8-functions-in-typescript) ⭐⭐

**Part C: Generics & Type-Level Programming**

9. [Generics](#9-generics) ⭐⭐⭐
10. [Type Operators: keyof, typeof & Indexed Access](#10-type-operators-keyof-typeof--indexed-access) ⭐⭐⭐
11. [Utility Types](#11-utility-types) ⭐⭐⭐
12. [Mapped Types](#12-mapped-types) ⭐⭐
13. [Conditional Types & infer](#13-conditional-types--infer) ⭐⭐
14. [Template Literal Types](#14-template-literal-types) ⭐

**Part D: Language Features & Tooling**

15. [Classes in TypeScript](#15-classes-in-typescript) ⭐⭐
16. [Enums vs Union Types vs const Objects](#16-enums-vs-union-types-vs-const-objects) ⭐⭐
17. [Type Assertions, Non-Null, satisfies & as const](#17-type-assertions-non-null-satisfies--as-const) ⭐⭐
18. [Type Compatibility: Structural Typing & Variance](#18-type-compatibility-structural-typing--variance) ⭐⭐
19. [Modules, Declaration Files & Augmentation](#19-modules-declaration-files--augmentation) ⭐⭐
20. [tsconfig & Strict Mode](#20-tsconfig--strict-mode) ⭐⭐
21. [Decorators](#21-decorators) ⭐

**Part E: Real-World TypeScript & Interview Rounds**

22. [Real-World Patterns](#22-real-world-patterns) ⭐⭐
23. [TypeScript with React](#23-typescript-with-react) ⭐⭐
24. [Type Challenges (Implement-It Questions)](#24-type-challenges-implement-it-questions) ⭐⭐⭐

**[Revision Cheat Sheet](#revision-cheat-sheet)**: one line per topic

**[Commonly Confused Pairs](#commonly-confused-pairs)**: interview traps side by side

---

## The Big Picture

TypeScript is **JavaScript plus a type checker that runs before your code does**. Every topic in this guide is either a way to **describe** values, a way to **refine** a description, or a way to **compute** new types from existing ones.

```
 ┌─ INTERVIEW ROUNDS ───────────────────────────────────────────────────────────┐
 │  Type challenges (24) · TS + React (23) · Real-world patterns (22)           │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ TOOLING ────────────────────────────────────────────────────────────────────┐
 │  Classes (15) · Enums (16) · Assertions (17) · Compatibility (18)            │
 │  Modules & .d.ts (19) · tsconfig (20) · Decorators (21)                      │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ COMPUTE TYPES ──────────────────────────────────────────────────────────────┐
 │  Generics (9) ──► keyof/typeof/T[K] (10) ──► Utility types (11)              │
 │          ──► Mapped (12) ──► Conditional + infer (13) ──► Template (14)      │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ REFINE TYPES ───────────────────────────────────────────────────────────────┐
 │  Unions & intersections (6) ──► Narrowing & guards (7) ──► Functions (8)     │
 └──────────────────────────────────────────────────────────────────────────────┘
 ┌─ DESCRIBE VALUES ────────────────────────────────────────────────────────────┐
 │  How TS works (1) ──► Basic types (2) ──► any/unknown/never (3)              │
 │          ──► Inference & literals (4) ──► Interfaces vs types (5)            │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**The one idea behind TypeScript:** *types exist only at compile time. The checker compares the **shape** of values (structural typing), then the types are erased and plain JavaScript runs.*

```
 .ts source ──► type checker (errors, editor hints) ──► erase types ──► .js ──► runtime
                      ▲                                                   │
                      └──── nothing about types survives here ◄───────────┘
                            (validate external data yourself: section 22.2)
```

**Threads that connect the topics**

1. **The safety thread.** `any` vs `unknown` ([3.1](#31-any-vs-unknown)) → narrowing ([7.1](#71-built-in-narrowing-typeof-instanceof-in-equality)) → custom type guards ([7.2](#72-custom-type-guards-is--assertion-functions)) → runtime validation with Zod ([22.2](#222-runtime-validation-with-zod)).
2. **The union thread.** Literal types ([4.2](#42-literal-types--widening)) → unions ([6.1](#61-union-types)) → discriminated unions ([7.3](#73-discriminated-unions)) → exhaustive checks with `never` ([7.4](#74-exhaustiveness-checking-with-never)) → enums vs unions ([16](#16-enums-vs-union-types-vs-const-objects)).
3. **The type-computation thread.** Generics ([9.1](#91-why-generics)) → `keyof`/`T[K]` ([10](#10-type-operators-keyof-typeof--indexed-access)) → mapped types ([12.1](#121-mapped-type-basics--modifiers)) → conditional types ([13.1](#131-conditional-type-basics)) → implementing utility types yourself ([24](#24-type-challenges-implement-it-questions)).
4. **The structural thread.** Structural typing ([1.2](#12-structural-typing-duck-typing)) → excess property checks ([18.2](#182-excess-property-checks)) → variance ([18.3](#183-variance-covariance--contravariance)) → branded types ([22.1](#221-branded-nominal-types)).

---

## 1. What TypeScript Is & How It Works

**Interview priority:** ⭐⭐⭐

### 1.1 TypeScript as a Compile-Time Superset of JavaScript

**Interview priority:** ⭐⭐⭐

**Explanation**
TypeScript is a **statically typed superset of JavaScript**: every valid JavaScript program is (mostly) valid TypeScript, and TypeScript adds type annotations that are **checked before the code runs** and then **erased**. The output is plain JavaScript.

Key consequences:

- **Types don't exist at runtime.** You can't check `if (x instanceof MyInterface)`. Data from APIs, `JSON.parse`, forms or `localStorage` is never checked automatically.
- **Type errors don't stop compilation by default.** `tsc` still emits JS unless `noEmitOnError` is on.
- **Type checking and transpiling are separate jobs.** Bundlers (Vite/esbuild, SWC, Babel) and Node's built-in type stripping just **remove** types without checking them; you run `tsc --noEmit` separately (usually in CI and the editor) to check.

```ts
interface User { id: number; name: string }

function greet(user: User): string {
  return `Hello ${user.name}`;
}

greet({ id: 1, name: 'Ana' });     // ✅
greet({ id: 1 });                  // ❌ compile error: 'name' is missing

// After compilation (types erased):
// function greet(user) { return `Hello ${user.name}`; }

const data: User = JSON.parse('{"id":"oops"}'); // ✅ compiles: TS trusts you
data.name.toUpperCase();                        // 💥 runtime crash
```

**Scenario:** *"Why use TypeScript if it doesn't check anything at runtime?"* Most bugs are caught while writing code: typos, wrong argument shapes, missing null checks, broken refactors. The editor gets accurate autocomplete and safe renames. For data crossing a boundary (API, user input), you add runtime validation ([22.2](#222-runtime-validation-with-zod)).

**Tip:** Mention the trade-off: a build step, a learning curve and some type gymnastics for library code, in exchange for safer refactoring at scale.

---

### 1.2 Structural Typing (Duck Typing)

**Interview priority:** ⭐⭐⭐

**Explanation**
TypeScript is **structurally typed**: two types are compatible if their **shapes** match, regardless of their names. Java and C# are **nominally typed** (the declared name must match). "If it walks like a duck and quacks like a duck, it's a duck."

```ts
interface Point { x: number; y: number }
class Coordinate { constructor(public x: number, public y: number) {} }

const p: Point = new Coordinate(1, 2); // ✅ same shape, different name

function logPoint(pt: Point) { console.log(pt.x, pt.y); }
const point3D = { x: 1, y: 2, z: 3 };
logPoint(point3D);                      // ✅ extra properties are fine for a variable
logPoint({ x: 1, y: 2, z: 3 });         // ❌ excess property check on a fresh object literal
```

**Scenario:** *"`UserId` and `OrderId` are both `string`, and a function got them swapped without an error."* Structural typing treats them as the same. Use **branded types** to make them incompatible ([22.1](#221-branded-nominal-types)).

**Tip:** The excess property error is a special case for **object literals**, not a general rule. See [18.2](#182-excess-property-checks).

---

### 1.3 The Compiler, Type Stripping & TypeScript 7

**Interview priority:** ⭐

**Explanation**

- `tsc` type-checks and emits JS plus `.d.ts` files.
- **Type-stripping tools** (esbuild, SWC, Babel, Node's built-in TypeScript support) delete types fast but don't check them. They can't handle features that generate runtime code, such as `enum` and `namespace`; the `erasableSyntaxOnly` flag (TS 5.8) warns you about those.
- The TypeScript team is porting the compiler to **Go** (TypeScript 7, "Project Corsa"), with roughly 10× faster type checking. The language itself stays the same.

```bash
tsc --noEmit            # type-check only (CI / pre-commit)
node app.ts             # recent Node strips types and runs (no checking)
```

---

### 1.4 Interview Questions

**Q1. What is TypeScript and why use it?** ⭐
A superset of JavaScript that adds static types, checked at compile time and then erased. It catches type bugs before runtime, gives accurate editor autocomplete and safe refactoring, and documents intent in the code. The cost is a build step and some learning curve.

**Q2. Does TypeScript check types at runtime?** ⭐
No. Types are erased during compilation, so runtime code is plain JavaScript. External data (API responses, `JSON.parse`, user input) must be validated with code, for example with Zod or custom type guards.

**Q3. What is structural typing?** ⭐
Types are compatible if their shapes are compatible, not because they share a name. A class instance can be assigned to an interface it never declared it implements, as long as it has the required properties.

**Q4. Will TypeScript code with type errors still compile?**
By default, yes: `tsc` reports the errors but still emits JavaScript. Set `noEmitOnError` to prevent that. Bundlers that only strip types never report type errors at all, which is why you run `tsc --noEmit` separately.

**Q5. What's the difference between TypeScript and JavaScript at runtime?**
None. After compilation it's the same JavaScript. Only a few TS features generate code (`enum`, `namespace`, parameter properties, legacy decorators); everything else just disappears.

**Q6. What is `tsc --noEmit` used for?**
Running the type checker without writing output files. Projects that build with Vite, esbuild or SWC use it in CI and pre-commit hooks, because those tools don't check types.

---

## 2. Basic Types

**Interview priority:** ⭐⭐⭐

### 2.1 Primitives, Arrays, Tuples & Objects

**Interview priority:** ⭐⭐⭐

**Explanation**
TypeScript types mirror JavaScript values: `string`, `number`, `boolean`, `bigint`, `symbol`, `null`, `undefined`, plus object types. Always use the **lowercase** names; `String`, `Number` and `Boolean` are wrapper object types.

- **Arrays**: `number[]` or `Array<number>`.
- **Tuples**: fixed-length arrays with a type per position, optionally with labels, optional elements and rest elements.
- **Object types**: written inline or as an interface/type alias.
- **Optional** (`?`) and **readonly** properties.

```ts
let title: string = 'TS';
let count: number = 42;
let big: bigint = 100n;

const ids: number[] = [1, 2, 3];
const names: Array<string> = ['a', 'b'];
const matrix: number[][] = [[1, 2], [3, 4]];

// Tuples
let pair: [string, number] = ['age', 30];
type Range = [start: number, end: number];         // labelled
type Args = [url: string, retries?: number];       // optional element
type Log = [level: string, ...messages: string[]]; // rest element

// Readonly
const frozen: readonly number[] = [1, 2];
// frozen.push(3);  ❌

// Object types
let user: { id: number; name: string; email?: string; readonly createdAt: Date };
```

**Scenario:** *"A hook returns `[value, setValue]`, but callers get `(string | Function)[]`."* TS inferred an array, not a tuple. Add a return type `[string, (v: string) => void]` or return `[value, setValue] as const`.

**Tip:** `readonly` is compile-time only, and it's **shallow**.

---

### 2.2 `null`, `undefined` & `strictNullChecks`

**Interview priority:** ⭐⭐

**Explanation**
With `strictNullChecks` (part of `strict`), `null` and `undefined` are **separate types** that you must include explicitly. Without it, they can be assigned to anything, which hides the most common runtime error ("cannot read property of undefined").

```ts
function findUser(id: number): User | undefined {
  return users.find(u => u.id === id);
}

const u = findUser(1);
u.name;            // ❌ 'u' is possibly 'undefined'
u?.name;           // ✅ string | undefined
if (u) u.name;     // ✅ narrowed to User

// Optional property vs property that can be undefined
interface A { x?: number }              // may be missing
interface B { x: number | undefined }   // must be present, may be undefined
const b: B = {};                        // ❌ x is required
```

**Tip:** `exactOptionalPropertyTypes` makes `x?: number` reject an explicit `x: undefined`; mention it as a stricter option.

---

### 2.3 Interview Questions

**Q1. What's the difference between `string` and `String`?** ⭐
`string` is the primitive type you should always use. `String` is the type of the wrapper object created by `new String()`. Primitives are assignable to `String`, but not the other way round, and using wrapper types is a lint error.

**Q2. What is a tuple?** ⭐
An array with a fixed number of elements where each position has its own type, like `[string, number]`. Tuples can have labels, optional elements and rest elements. React's `useState` returns a tuple.

**Q3. `number[]` vs `Array<number>`?**
They're identical. `number[]` is the common style; `Array<T>` reads better for complex element types like `Array<string | number>`. `readonly number[]` is the same as `ReadonlyArray<number>`.

**Q4. What does `strictNullChecks` do?** ⭐
It makes `null` and `undefined` their own types, so `string` no longer accepts them. You must handle the "missing" case with narrowing, `?.` or `??`, which catches a huge class of runtime errors.

**Q5. What's the difference between `x?: number` and `x: number | undefined`?**
`x?:` means the property may be absent. `x: number | undefined` means the property must be present but its value can be `undefined`. With `exactOptionalPropertyTypes`, `x?:` also rejects an explicit `undefined`.

**Q6. Is `readonly` enforced at runtime?**
No. It's a compile-time check and it's shallow. Use `Object.freeze` for runtime immutability.

---

## 3. any, unknown, never & void

**Interview priority:** ⭐⭐⭐

### 3.1 `any` vs `unknown`

**Interview priority:** ⭐⭐⭐

**Explanation**
Both accept any value. The difference is what you can do with it afterwards:

- **`any`** switches the type checker **off**. You can call it, read any property, and assign it to anything. It also spreads: anything derived from `any` is `any`.
- **`unknown`** is the **type-safe** version. You can't use it until you narrow it (with `typeof`, `instanceof`, a type guard or validation).

```ts
let a: any = JSON.parse(input);
a.foo.bar();               // ✅ compiles, may crash at runtime
const n: number = a;       // ✅ any is assignable to everything

let u: unknown = JSON.parse(input);
u.foo;                     // ❌ 'u' is of type 'unknown'
const m: number = u;       // ❌
if (typeof u === 'string') u.toUpperCase();     // ✅ after narrowing

// catch variables are unknown with useUnknownInCatchVariables (part of strict)
try { risky(); } catch (err) {
  if (err instanceof Error) console.error(err.message);
}
```

**Scenario:** *"How do you type the result of `fetch().then(r => r.json())`?"* `res.json()` returns `Promise<any>`. Treat it as `unknown` and validate it (Zod or a type guard) before using it. Writing `as User` only silences the checker.

**Tip:** In type-system terms, `unknown` is the **top type** (everything is assignable to it) and `never` is the **bottom type** (it's assignable to everything). `any` is both at once, which is why it breaks safety.

---

### 3.2 `never` & `void`

**Interview priority:** ⭐⭐⭐

**Explanation**

- **`void`**: a function's return value isn't meant to be used. It may still return `undefined`.
- **`never`**: a value that **can never exist**. Used for functions that never return (always throw, infinite loops), for impossible branches after full narrowing, and as an "empty" result in conditional types (unions drop `never`).

```ts
function log(msg: string): void { console.log(msg); }

function fail(message: string): never {
  throw new Error(message);
}

type Shape = 'circle' | 'square';
function area(s: Shape) {
  switch (s) {
    case 'circle': return 1;
    case 'square': return 2;
    default:
      const exhaustive: never = s;   // ✅ s is never here; errors if a new shape is added
      return exhaustive;
  }
}

type T = string | never;   // string: never disappears from unions

// A callback typed as returning void may return a value: it's just ignored
const nums: number[] = [];
[1, 2].forEach(n => nums.push(n)); // push returns number; fine for a void callback
```

**Tip:** A function **type** with a `void` return accepts functions that return values (callers will ignore them). A function **declaration** with `: void` must not return a value.

---

### 3.3 Interview Questions

**Q1. What's the difference between `any` and `unknown`?** ⭐
Both accept any value. `any` disables type checking, so you can do anything with it and it spreads silently. `unknown` forces you to narrow the type before using it. Prefer `unknown` for values of uncertain type, like parsed JSON or caught errors.

**Q2. What is `never` used for?** ⭐
For values that can't exist: return type of functions that always throw or never end, the type left in a branch after every case is handled (exhaustiveness checks), and filtering in conditional types, because `never` disappears from unions.

**Q3. `void` vs `undefined` as a return type?**
`void` says "don't use the return value". `undefined` says "this returns the value `undefined`", and callers can rely on that. A callback type returning `void` accepts functions that return something; one returning `undefined` doesn't.

**Q4. Why is `any` considered harmful?**
It turns off checking for that value and everything derived from it, hiding bugs and spreading through the codebase. Use `unknown`, generics or proper types instead; enable `noImplicitAny` and lint against explicit `any`.

**Q5. What is the type of a caught error in TypeScript?**
`unknown` with `strict` (via `useUnknownInCatchVariables`), otherwise `any`. Anything can be thrown in JavaScript, so narrow with `err instanceof Error` before reading `.message`.

**Q6. What's the result of `string | never` and `string & never`?**
`string | never` is `string` (never adds nothing to a union). `string & never` is `never` (nothing is both).

---

## 4. Type Inference, Literal Types & Widening

**Interview priority:** ⭐⭐

### 4.1 Type Inference

**Interview priority:** ⭐⭐

**Explanation**
TypeScript **infers** types from values, so you don't annotate everything. Good practice:

- Let TS infer **local variables** and simple return types.
- **Annotate function parameters** (they can't be inferred, except for callbacks where the context provides the type).
- **Annotate exported function return types** in libraries, so a change in the body doesn't silently change the public API.

```ts
let count = 0;                         // number
const names = ['a', 'b'];              // string[]
const mixed = [1, 'a'];                // (string | number)[]

function add(a: number, b: number) {   // params annotated
  return a + b;                        // return inferred: number
}

// Contextual typing: callback params inferred from the array type
[1, 2, 3].map(n => n.toFixed(2));      // n: number

// Best common type / empty array
const empty = [];                      // any[] (evolving array) → annotate: const empty: string[] = []
```

---

### 4.2 Literal Types & Widening

**Interview priority:** ⭐⭐⭐

**Explanation**

**1. What is a literal type?**
A **literal type** is a type with exactly **one** value. `string` allows any string; the type `'GET'` allows only the string `'GET'`.

- String literals: `'GET'`, `'success'`
- Number literals: `200`, `404`
- Boolean literals: `true`, `false` (`boolean` is really just `true | false`)
- BigInt literals: `10n`

```ts
let status: 'success' = 'success';
status = 'success';   // ✅
status = 'error';     // ❌ Type '"error"' is not assignable to type '"success"'
```

**2. Literal types become useful in unions**
On its own a single literal isn't very useful. A **union of literals** models a fixed set of options, a lighter alternative to `enum`.

```ts
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type StatusCode = 200 | 201 | 400 | 404 | 500;
type Size = 'sm' | 'md' | 'lg';

function request(url: string, method: HttpMethod) {}
request('/users', 'GET');    // ✅
request('/users', 'FETCH');  // ❌ caught at compile time (typos too: 'get', 'Post')

function Button(props: { size: Size }) {}
Button({ size: 'xl' });      // ❌ editor autocompletes only 'sm' | 'md' | 'lg'
```

**3. What is widening?**
**Widening** is when TS infers a **broader** type (`string`) instead of the literal (`'GET'`). The rule of thumb: *if the value can change, TS widens it.*

| Declaration | Inferred type | Why |
|---|---|---|
| `const x = 'GET'` | `'GET'` | `const` can never be reassigned |
| `let x = 'GET'` | `string` | `let` might be reassigned to another string |
| `var x = 42` | `number` | same as `let` |
| `let x = true` | `boolean` | same rule for booleans |
| `const obj = { m: 'GET' }` | `{ m: string }` | properties are mutable (`obj.m = 'POST'` is allowed) |
| `const arr = ['a', 'b']` | `string[]` | elements are mutable (`arr.push('c')`) |
| `let x = 'GET' as const` | `'GET'` | `as const` blocks widening |
| `let x: 'GET' = 'GET'` | `'GET'` | explicit annotation wins |

```ts
const a = 'GET';      // 'GET'
let b = a;            // string  ← widened again when copied into a mutable `let`

const c: 'GET' = 'GET';
let d = c;            // 'GET'   ← an annotated literal does NOT widen on copy
```

**4. Widening in objects: the most common bug**
`const` only protects the **variable binding**, not what's inside the object. So object properties are widened.

```ts
const config = { method: 'GET', retries: 3 };
// { method: string; retries: number }

request('/api', config.method);
// ❌ Argument of type 'string' is not assignable to parameter of type 'HttpMethod'
```

Five ways to fix it:

```ts
// Fix 1: as const on the whole object (everything readonly + literal)
const c1 = { method: 'GET', retries: 3 } as const;
// { readonly method: 'GET'; readonly retries: 3 }

// Fix 2: as const on just one property (rest stays mutable/wide)
const c2 = { method: 'GET' as const, retries: 3 };
// { method: 'GET'; retries: number }

// Fix 3: annotate the object with a type
type Config = { method: HttpMethod; retries: number };
const c3: Config = { method: 'GET', retries: 3 };
// c3.method is HttpMethod (the wider union, not 'GET')

// Fix 4: satisfies (TS 4.9) — checks against the type but keeps the literal
const c4 = { method: 'GET', retries: 3 } satisfies Config;
// c4.method is 'GET'; a typo like 'GTE' is still an error

// Fix 5: pass the literal inline — contextual typing, no widening
request('/api', 'GET');
```

**5. Widening in arrays and tuples**

```ts
const arr = ['admin', 'editor'];           // string[]
const tup = ['admin', 'editor'] as const;  // readonly ['admin', 'editor']

const point = [10, 20];                    // number[]   (not a tuple!)
const point2 = [10, 20] as const;          // readonly [10, 20]

// Common in custom React hooks: return a tuple, not an array
function useToggle(initial: boolean) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn(v => !v);
  return [on, toggle] as const;            // readonly [boolean, () => void]
  // without as const: (boolean | (() => void))[]  → destructuring loses types
}
const [isOpen, toggleOpen] = useToggle(false);
```

**6. Widening of function return types**
A function returning a **single** literal has its return type widened; a **union** of literals is kept.

```ts
function getMethod() { return 'GET'; }              // returns string
function pick(flag: boolean) { return flag ? 'a' : 'b'; } // returns 'a' | 'b'

function getMethod2(): HttpMethod { return 'GET'; } // annotate to control it
function getMethod3() { return 'GET' as const; }    // returns 'GET'
```

**7. `as const` in detail**
`as const` asks TS for the **narrowest** possible type:

- strings/numbers/booleans → literal types
- object properties → `readonly`, recursively (deep)
- arrays → `readonly` tuples

```ts
const theme = {
  colors: { primary: '#007bff', danger: '#dc3545' },
  sizes: [8, 16, 24],
} as const;
// {
//   readonly colors: { readonly primary: '#007bff'; readonly danger: '#dc3545' };
//   readonly sizes: readonly [8, 16, 24];
// }

theme.colors.primary = 'red';  // ❌ readonly (compile time only!)
```

⚠️ `as const` is **compile-time only**. Nothing is frozen at runtime; use `Object.freeze` for that (which is shallow).

**8. Deriving types from `as const` values (single source of truth)**

```ts
// Union from an array
const ROLES = ['admin', 'editor', 'viewer'] as const;
type Role = typeof ROLES[number];       // 'admin' | 'editor' | 'viewer'

// Runtime check + type guard from the same list
function isRole(x: string): x is Role {
  return (ROLES as readonly string[]).includes(x);
}

// Enum alternative: object + as const
const Status = { Active: 'active', Inactive: 'inactive' } as const;
type Status = typeof Status[keyof typeof Status]; // 'active' | 'inactive'
Status.Active;                                    // usable like an enum value
```

Add `'owner'` to `ROLES` and both the runtime list and the `Role` type update together.

**9. `const` type parameters (TS 5.0)**
Generics widen too. A `const` type parameter makes the function infer literals as if the caller had written `as const`.

```ts
function routes<T>(r: T) { return r; }
const r1 = routes(['home', 'about']);        // string[]

function routes2<const T>(r: T) { return r; }
const r2 = routes2(['home', 'about']);       // readonly ['home', 'about']

function routes3<const T extends readonly string[]>(r: T): T[number] { return r[0]; }
const first = routes3(['home', 'about']);    // 'home' | 'about'
```

**Common pitfalls**

- **Readonly arrays don't fit mutable parameters:** a function taking `string[]` rejects a `readonly ['a', 'b']`. Type parameters as `readonly string[]` if you don't mutate them.
- **`let` with literals:** `let dir = 'left'; move(dir)` fails if `move` expects `'left' | 'right'`. Use `const`, or annotate: `let dir: Direction = 'left'`.
- **Annotation vs `satisfies`:** annotating (`const c: Config`) widens properties to the declared type; `satisfies` validates but keeps the literals.
- **`as const` ≠ `Object.freeze`:** one is type-level and deep, the other is runtime and shallow.

**Scenario:** *"You want a list of allowed values at runtime and a matching type, without writing them twice."* Declare the array `as const`, then derive the union with `typeof ARR[number]`.

**Scenario:** *"A config object is passed to a function expecting `'GET' | 'POST'` and fails with 'string is not assignable'."* The property was widened. Use `as const`, `satisfies`, or annotate the object with a type.

**Tip:** `const` **type parameters** (TS 5.0) let a generic function infer literal types as if the caller wrote `as const`: `function f<const T>(x: T)`.

---

### 4.3 Interview Questions

**Q1. When should you add type annotations?** ⭐
Always on function parameters, and on exported function return types and public APIs. Let TS infer local variables and simple internal returns. Annotate when inference gives something too wide (like `any[]` for an empty array) or when you want an error at the definition rather than at the usage.

**Q2. What is a literal type?**
A type representing one exact value, such as `'success'` or `200`. Unions of literals (`'GET' | 'POST'`) are TypeScript's main way to model a fixed set of options.

**Q3. What is type widening?** ⭐
When TS infers a more general type than the literal value: `let x = 'a'` becomes `string` because it could be reassigned. Object properties are widened too. `const`, `as const`, explicit annotations or `const` type parameters prevent it.

**Q4. What does `as const` do?** ⭐
It infers the narrowest types possible: literal values instead of `string`/`number`, `readonly` properties, and readonly tuples instead of arrays. It's a compile-time hint and doesn't freeze anything at runtime.

**Q5. How do you derive a union type from an array of strings?**
Declare it `as const` and index it with `number`: `const SIZES = ['s', 'm', 'l'] as const; type Size = typeof SIZES[number];`.

---

## 5. Object Types: Interfaces vs Type Aliases

**Interview priority:** ⭐⭐⭐

### 5.1 Interface vs Type: The Differences

**Interview priority:** ⭐⭐⭐

**Explanation**
Both describe object shapes and are interchangeable in most code. The real differences:

| | `interface` | `type` alias |
|---|---|---|
| Object shapes | ✅ | ✅ |
| Unions, primitives, tuples, function types | ❌ (only object-like) | ✅ |
| Mapped / conditional types | ❌ | ✅ |
| Extending | `extends` (checks conflicts, errors clearly) | `&` intersection (conflicts become `never`) |
| **Declaration merging** (reopen and add fields) | ✅ | ❌ (duplicate name error) |
| Class `implements` | ✅ | ✅ (if object-like) |
| Error messages & performance | Shown by name; cached relationships are faster for large hierarchies | Sometimes expanded inline |

```ts
interface User { id: number; name: string }
interface Admin extends User { permissions: string[] }

type Status = 'active' | 'banned';              // only possible with type
type Pair = [number, number];
type Handler = (e: Event) => void;
type AdminT = User & { permissions: string[] };

// Declaration merging (interfaces only)
interface Window { analytics: Analytics }       // adds to the global Window type
interface User { email: string }                // User now has id, name, email
```

**Scenario:** *"Which does your team use?"* A common rule: `interface` for object shapes and public APIs (extendable, clearer errors), `type` for unions, tuples, functions and computed types. The important thing is consistency.

**Tip:** Declaration merging is why library typings use interfaces: you can extend `Window`, Express's `Request` or a theme type without editing the library ([19.3](#193-module-augmentation--global-declarations)).

---

### 5.2 Index Signatures & Record

**Interview priority:** ⭐⭐

**Explanation**
An **index signature** describes objects with unknown keys but known value types. `Record<K, V>` is the utility-type equivalent.

```ts
interface Scores { [player: string]: number }
const scores: Scores = { ana: 10, bo: 7 };

type ScoresR = Record<string, number>;          // same thing
type RoleFlags = Record<'admin' | 'user', boolean>; // fixed keys: all required

// noUncheckedIndexedAccess: reading an index may return undefined
const s = scores['zed'];   // number (default) — but it's actually undefined at runtime!
                           // number | undefined with noUncheckedIndexedAccess ✅
```

**Is `Record` a TypeScript term?**
Yes. `Record` is a **built-in TypeScript utility type** (like `Partial` and `Pick`, see section 11). It's available everywhere without an import. `Record<K, V>` means *"an object whose keys are of type `K` and whose values are of type `V`"*.

TypeScript defines it in `lib.es5.d.ts` as a **mapped type** (section 12):

```ts
type Record<K extends keyof any, T> = {
  [P in K]: T;   // for every key P in K, the value is T
};
// keyof any = string | number | symbol (everything allowed as an object key)
```

**Two ways to use `Record`**

**1. Open keys (a dictionary).** Any string key is allowed:

```ts
const scores2: Record<string, number> = { ana: 10, bo: 7 };
scores2.zed = 5;        // ✅ any string key
scores2.ana = 'ten';    // ❌ value must be a number

// Same as the index signature: { [key: string]: number }
```

**2. Fixed keys (a union of literals).** Every key is **required** and no extra keys are allowed. This is where `Record` is more useful than an index signature:

```ts
type Role = 'admin' | 'editor' | 'viewer';

const permissions: Record<Role, string[]> = {
  admin: ['read', 'write', 'delete'],
  editor: ['read', 'write'],
  viewer: ['read'],
};
// ❌ Leave out 'viewer' → error: property 'viewer' is missing
// ❌ Add 'guest'       → error: unknown property
```

That's a handy way to make sure every case is handled. Add `'owner'` to `Role` and TypeScript flags every `Record<Role, …>` that's missing it.

More examples:

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';
const statusColor: Record<Status, string> = {
  idle: 'gray', loading: 'blue', success: 'green', error: 'red',
};

// Look up users by id
const usersById: Record<string, User> = {};

// Make the keys optional with Partial
const overrides: Partial<Record<Role, boolean>> = { admin: true };
```

**Record vs index signature**

| | `Record<K, V>` | `{ [key: string]: V }` |
|---|---|---|
| Open string keys | ✅ `Record<string, V>` | ✅ |
| Fixed keys from a union | ✅ `Record<'a' \| 'b', V>` | ❌ index signatures can't use literal unions |
| Can be an `interface` | ❌ (it's a type alias) | ✅ |
| Can be combined with named properties | via `&` | ✅ `{ [k: string]: V; id: string }` |

**Don't confuse it with**

- **JavaScript:** there's no `Record` in JS. It's TypeScript-only and is removed when the code compiles to plain objects. (A separate JS proposal, "Records & Tuples" for immutable `#{}` objects, was unrelated and was withdrawn.)
- **Java or C# `record`:** those are a kind of class for immutable data. TypeScript's `Record` is only a type that describes an object's shape.

**Interview one-liner:** *"`Record<K, V>` is a built-in TypeScript utility type for an object with keys of type `K` and values of type `V`. With `string` keys it's a dictionary. With a union of literals it forces every key to be present, which is great for lookup tables like status → color."*

**Tip:** Turning on `noUncheckedIndexedAccess` is a senior-level recommendation: it makes array and dictionary lookups honest.

---

### 5.3 Interview Questions

**Q1. What's the difference between `interface` and `type`?** ⭐
Both can describe object shapes. `type` can also describe unions, primitives, tuples, functions, mapped and conditional types. `interface` supports declaration merging and `extends`, which gives clearer errors for conflicting properties. Use interfaces for object shapes and public contracts, types for everything else, and be consistent.

**Q2. What is declaration merging?** ⭐
Declaring the same interface name more than once merges all the members into one interface. It's used to extend global or library types, such as adding a property to `Window` or Express's `Request`. Type aliases can't merge.

**Q3. `extends` vs `&` intersection?**
Both combine object types. `extends` checks that overridden properties are compatible and reports an error if not. With `&`, conflicting properties silently become `never` (for example, `{ a: string } & { a: number }` gives `a: never`).

**Q4. What is an index signature?**
A way to type objects with arbitrary keys: `{ [key: string]: number }`. All declared properties must be compatible with it. `Record<string, number>` is the equivalent utility type.

**Q5. Can a class implement a type alias?**
Yes, as long as the alias describes an object type (not a union). `implements` only checks the class's shape; it doesn't add anything to it.

**Q6. What does `noUncheckedIndexedAccess` do?**
It adds `| undefined` to the result of index access on arrays and index signatures, because the key might not exist. It forces you to handle missing entries.

---

## 6. Union & Intersection Types

**Interview priority:** ⭐⭐⭐

### 6.1 Union Types

**Interview priority:** ⭐⭐⭐

**Explanation**
A **union** `A | B` means the value is **one of** these types. You can only use members **common to all** of them until you narrow ([7](#7-type-narrowing--type-guards)).

```ts
type Id = string | number;

function format(id: Id) {
  id.toUpperCase();             // ❌ doesn't exist on number
  return typeof id === 'string' ? id.toUpperCase() : id.toFixed(0); // ✅ narrowed
}

type Status = 'idle' | 'loading' | 'success' | 'error';  // union of literals

// For object unions, only shared properties are accessible directly
type Cat = { kind: 'cat'; meow(): void };
type Dog = { kind: 'dog'; bark(): void };
function speak(pet: Cat | Dog) {
  pet.kind;                     // ✅ on both
  pet.meow();                   // ❌ not on Dog
}
```

**Tip:** Think of types as **sets of values**. A union is a bigger set (more values allowed, fewer operations safe); an intersection is a smaller set.

---

### 6.2 Intersection Types

**Interview priority:** ⭐⭐

**Explanation**
An **intersection** `A & B` means the value is **both** types at once: it has all properties of each. Used for combining object types and mixins.

**In simple words**
Read `&` as **"AND"**. `A & B` means *"this value must satisfy `A` **and** also satisfy `B`"*. For object types, that means the value must have **every property from `A` plus every property from `B`**.

A real-life comparison: a job ad asks for someone who *"knows React **and** knows Node"*. A candidate who knows only React doesn't qualify, and neither does one who knows only Node. You need someone with **both** skills. That's an intersection.

Compare with a union (6.1): `A | B` is **"OR"**. The value only needs to be one of them.

| | Union `A \| B` | Intersection `A & B` |
|---|---|---|
| Read as | A **or** B | A **and** B |
| Value must have | the properties of one of them | the properties of both |
| What you can safely use | only what's common to both (until you narrow) | everything from both |
| Typical use | "this can be one of several things" | "combine several pieces into one type" |

**1. Basic example: combining object types**

```ts
type Timestamps = { createdAt: Date; updatedAt: Date };
type Post = { id: number; title: string } & Timestamps;

const post: Post = { id: 1, title: 'TS', createdAt: new Date(), updatedAt: new Date() };

// ❌ Missing createdAt/updatedAt → error: the value must satisfy BOTH parts
const bad: Post = { id: 1, title: 'TS' };
```

`Post` behaves like one combined type: `{ id: number; title: string; createdAt: Date; updatedAt: Date }`.

**2. Why use it? Reusable building blocks**
Write small types once and combine them, instead of copying the same properties into many types:

```ts
type WithId = { id: string };
type WithTimestamps = { createdAt: Date; updatedAt: Date };
type WithAuthor = { authorId: string };

type User    = WithId & WithTimestamps & { name: string; email: string };
type Comment = WithId & WithTimestamps & WithAuthor & { text: string };
type Article = WithId & WithTimestamps & WithAuthor & { title: string; body: string };
```

Change `WithTimestamps` once (say, add `deletedAt?: Date`) and every type that uses it updates.

**3. Common real-world uses**

```ts
// a) React: your own props + all native <button> props
type ButtonProps = { variant: 'primary' | 'secondary' } &
  React.ButtonHTMLAttributes<HTMLButtonElement>;
// <Button variant="primary" onClick={...} disabled type="submit" />

// b) API responses: a generic wrapper + the actual data
type ApiMeta = { status: number; requestId: string };
type UserResponse = ApiMeta & { data: User };

// c) Merging two objects: the result has the properties of both
function merge<A extends object, B extends object>(a: A, b: B): A & B {
  return { ...a, ...b };
}
const merged = merge({ name: 'Ana' }, { age: 30 });
merged.name;  // string
merged.age;   // number

// d) Adding something to an existing type for one use case
type AuthedRequest = Request & { user: { id: string; role: string } };
```

**4. What happens when both sides have the same property?**
TypeScript intersects the property types too:

```ts
// Same property, compatible types → fine
type A = { id: string; name: string };
type B = { id: string; age: number };
type AB = A & B;            // { id: string; name: string; age: number }

// Same property, one narrower → you get the narrower one
type C = { status: string } & { status: 'active' | 'inactive' };
// status: 'active' | 'inactive'

// Optional on one side, required on the other → required wins
type D = { email?: string } & { email: string };
// email: string (required)

// Same property, conflicting types → that property becomes never
type Weird = { id: string } & { id: number };   // id: never → impossible to create
// No value can be a string AND a number, so you can never build a Weird object.
```

⚠️ The conflict case does **not** give an error where you declare the type. You only find out later, when you try to create a value. `interface ... extends` reports the conflict immediately:

```ts
interface X { id: string }
interface Y extends X { id: number }  // ❌ error right here: incompatible property 'id'
```

That's one reason many teams prefer `interface extends` for building object hierarchies (see 5.1).

**5. Intersections of primitives are usually `never`**

```ts
type Impossible = string & number;   // never — nothing is both a string and a number
type AlsoNever = 'a' & 'b';          // never
```

But a primitive intersected with an object type is useful. This is called a **branded type**:

```ts
type UserId  = string & { __brand: 'UserId' };
type OrderId = string & { __brand: 'OrderId' };

function getUser(id: UserId) {}

const uid = 'u_123' as UserId;
const oid = 'o_999' as OrderId;

getUser(uid);       // ✅
getUser(oid);       // ❌ OrderId is not a UserId, even though both are strings
getUser('u_123');   // ❌ a plain string isn't branded
```

At runtime they're still plain strings. The brand only exists at compile time, to stop you from mixing up IDs.

**6. "AND gives more properties but fewer values": the sets view**
This often confuses people. Think of a type as the **set of values** it allows:

- `{ name: string }` allows **every** object with a `name`. That's a huge set.
- `{ name: string } & { age: number }` allows only objects that have a `name` **and** an `age`. That's a **smaller** set of values.

So an intersection **adds properties** (more requirements) but **allows fewer values**. A union is the opposite: fewer guaranteed properties, more values allowed.

**7. Intersections of functions = overloads**

```ts
type F = ((x: string) => string) & ((x: number) => number);
declare const f: F;
f('hi');   // string
f(42);     // number
```

The function must handle both call signatures, so it behaves like an overloaded function (see 8.2).

**8. Mixing unions and intersections**
`&` distributes over `|`, the way multiplication distributes over addition:

```ts
type Shape = ({ kind: 'circle'; radius: number } | { kind: 'square'; side: number })
  & { color: string };
// = { kind: 'circle'; radius: number; color: string }
// | { kind: 'square'; side: number; color: string }
```

Every shape gets a `color`, and each variant keeps its own properties.

**Common pitfalls**

- **Expecting an error on conflicts:** `{ id: string } & { id: number }` compiles fine and silently makes `id: never`. Use `interface extends` if you want the error up front.
- **Confusing `&` with `|`:** `string & number` is not "string or number" (that's `|`). It's `never`.
- **Too many `&`s in hover tooltips:** an intersection can show as `A & B & C` instead of the combined shape. A small helper flattens it for readability:
  ```ts
  type Prettify<T> = { [K in keyof T]: T[K] } & {};
  type Flat = Prettify<User>;  // shows every property in one object
  ```

**Interview one-liner:** *"An intersection `A & B` is a type that's A **and** B at the same time, so it has all the properties of both. I use it to compose small reusable types, extend props like `React.ButtonHTMLAttributes`, and make branded types. If both sides have the same property with incompatible types, that property becomes `never`, and unlike `interface extends` you don't get an error where the type is declared."*

---

### 6.3 Interview Questions

**Q1. What's the difference between a union and an intersection?** ⭐
A union `A | B` is a value of either type, so only shared members are usable until you narrow. An intersection `A & B` is a value of both types at once, so it has every member from both.

**Q2. Why can't I access a property that exists on only one member of a union?** ⭐
Because TS can't be sure the value is that member. Narrow first with `typeof`, `in`, `instanceof` or a discriminant property.

**Q3. What is `string & number`?**
`never`. No value can be both a string and a number.

**Q4. What happens when intersected object types have the same property with different types?**
The property's type becomes the intersection of both, which is often `never`, so the object can't be created. `extends` on an interface would report this as an error instead.

**Q5. When would you use a union of literal types instead of `string`?**
Whenever the set of valid values is known: statuses, HTTP methods, sizes. You get autocomplete, typo detection and exhaustiveness checks, unlike plain `string`.

---

## 7. Type Narrowing & Type Guards

**Interview priority:** ⭐⭐⭐

### 7.1 Built-in Narrowing: typeof, instanceof, in, Equality

**Interview priority:** ⭐⭐⭐

**Explanation**
**Narrowing** is how TypeScript refines a wide type to a narrower one inside a code branch, by following your runtime checks (**control flow analysis**).

| Check | Narrows |
|---|---|
| `typeof x === 'string'` | Primitives, functions |
| `x instanceof Date` | Class instances |
| `'swim' in animal` | Object unions by property |
| `x === null`, `x === 'a'` | Literal and null checks |
| Truthiness `if (x)` | Removes `null`, `undefined` (and other falsy values) |
| `Array.isArray(x)` | Arrays |

```ts
function padLeft(value: string, padding: string | number) {
  if (typeof padding === 'number') return ' '.repeat(padding) + value; // number
  return padding + value;                                              // string
}

function handle(err: unknown) {
  if (err instanceof Error) return err.message;
  if (typeof err === 'string') return err;
  return 'Unknown error';
}

type Fish = { swim(): void };
type Bird = { fly(): void };
function move(a: Fish | Bird) {
  if ('swim' in a) a.swim();   // Fish
  else a.fly();                // Bird
}

function len(s: string | null) {
  if (!s) return 0;            // careful: '' is also falsy
  return s.length;
}
```

**Tip:** `typeof null === 'object'`, so `typeof x === 'object'` doesn't remove `null`. TS knows this and keeps `null` in the narrowed type.

---

### 7.2 Custom Type Guards (`is`) & Assertion Functions

**Interview priority:** ⭐⭐⭐

**Explanation**
When built-in checks aren't enough, write a function that returns a **type predicate** `value is Type`. If it returns `true`, TS narrows the argument. **Assertion functions** (`asserts value is Type`) throw instead of returning a boolean, and narrow the rest of the scope.

```ts
interface User { id: number; name: string }

function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' && value !== null &&
    'id' in value && typeof value.id === 'number' &&
    'name' in value && typeof value.name === 'string'
  );
}

const data: unknown = await res.json();
if (isUser(data)) data.name;   // ✅ User

function assertIsDefined<T>(val: T, msg?: string): asserts val is NonNullable<T> {
  if (val === undefined || val === null) throw new Error(msg ?? 'Value is not defined');
}

const el = document.getElementById('root');
assertIsDefined(el);
el.innerHTML = '';             // ✅ HTMLElement from here on

// Filtering with a type guard
const maybe = [1, null, 2, undefined];
const nums = maybe.filter((x): x is number => x != null);   // number[]
// TS 5.5+ infers simple predicates like this automatically
```

**Scenario:** *"A type guard returned true but the app still crashed."* Type guards are only as correct as their code; TS trusts the `is` claim completely. Keep guards strict or generate them from a schema (Zod).

---

### 7.3 Discriminated Unions

**Interview priority:** ⭐⭐⭐

**Explanation**
A **discriminated (tagged) union** is a union of object types that share a **literal property** (the discriminant), such as `kind`, `type` or `status`. Checking that property narrows to exactly one member. It's the main tool for **making impossible states impossible**.

```ts
// ❌ Loose shape allows nonsense: loading with an error AND data?
type BadState = { loading: boolean; data?: User[]; error?: string };

// ✅ Each state has exactly the fields it needs
type State =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: User[] }
  | { status: 'error'; error: string };

function render(state: State) {
  switch (state.status) {
    case 'loading': return 'Loading…';
    case 'success': return state.data.length;   // data available only here
    case 'error':   return state.error;
    case 'idle':    return null;
  }
}

// Redux-style actions
type Action =
  | { type: 'add'; item: string }
  | { type: 'remove'; id: number }
  | { type: 'clear' };
```

**Tip:** Destructuring the discriminant into a separate variable used to break narrowing; recent TS versions handle `const { status } = state` correctly, but `switch (state.status)` is the clearest.

---

### 7.4 Exhaustiveness Checking with `never`

**Interview priority:** ⭐⭐⭐

**Explanation**
After handling every member of a union, the remaining type is `never`. Assigning the value to `never` in the `default` branch makes the compiler **error when someone adds a new member** and forgets to handle it.

```ts
function assertNever(x: never): never {
  throw new Error(`Unhandled case: ${JSON.stringify(x)}`);
}

type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; h: number };   // newly added

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    default: return assertNever(s);
    // ❌ Argument of type '{ kind: "triangle"; ... }' is not assignable to 'never'
  }
}
```

**Scenario:** *"The backend added a new order status and the UI showed a blank row."* Model statuses as a union and use `assertNever` in every switch; adding the status to the type then fails the build at each place that needs updating.

---

### 7.5 Interview Questions

**Q1. What is type narrowing?** ⭐
Refining a broad type to a more specific one within a block, based on runtime checks TS understands: `typeof`, `instanceof`, `in`, equality, truthiness, `Array.isArray`, discriminant checks and custom type guards.

**Q2. What is a user-defined type guard?** ⭐
A function returning `value is SomeType`. When it returns true, TS treats the argument as `SomeType` in that branch. TS doesn't verify the logic, so a wrong guard creates false safety.

**Q3. What is a discriminated union?** ⭐
A union of object types sharing a literal "tag" property such as `type` or `status`. Checking the tag narrows to the matching member. It models state machines, API results and Redux actions so impossible combinations can't be represented.

**Q4. How do you make a switch statement exhaustive?** ⭐
In the `default` branch, pass the value to a function that takes `never` (or assign it to a `never` variable). If any case is missing, the leftover type isn't `never` and compilation fails.

**Q5. What's an assertion function?**
A function with return type `asserts x is T` (or `asserts x`) that throws if the condition fails. After calling it, TS narrows the variable for the rest of the scope. Node's `assert` is typed this way.

**Q6. How do you filter `null`s out of an array with the right type?**
`arr.filter((x): x is T => x != null)`. Since TS 5.5, simple filters like `arr.filter(x => x != null)` infer the predicate automatically.

**Q7. Why doesn't `typeof x === 'object'` remove `null`?**
Because at runtime `typeof null` is `'object'`, and TS models that. Add `x !== null` as well.

---

## 8. Functions in TypeScript

**Interview priority:** ⭐⭐

### 8.1 Typing Functions: Parameters, Returns & Function Types

**Interview priority:** ⭐⭐⭐

**Explanation**

```ts
// Declaration
function add(a: number, b: number = 0, ...rest: number[]): number {
  return a + b + rest.reduce((s, n) => s + n, 0);
}

// Function type alias / call signature
type Comparator<T> = (a: T, b: T) => number;
interface Formatter { (value: number): string; locale: string } // callable with a property

// Optional parameters must come after required ones
function greet(name: string, title?: string) {}

// Object parameter with destructuring + defaults
function connect({ host, port = 5432 }: { host: string; port?: number }) {}

// Typing `this`
function onClick(this: HTMLButtonElement, e: MouseEvent) { this.disabled = true; }
```

**Tip:** Prefer an options object over many optional positional parameters: easier to read and extend.

---

### 8.2 Function Overloads

**Interview priority:** ⭐⭐

**Explanation**
**Overloads** describe a function that returns different types depending on its arguments. You write several **overload signatures** (what callers see) followed by one **implementation signature** (not visible to callers) that's compatible with all of them.

```ts
function parse(input: string): object;
function parse(input: string, asArray: true): object[];
function parse(input: string, asArray?: boolean): object | object[] {
  const data = JSON.parse(input);
  return asArray ? [].concat(data) : data;
}

parse('{}');          // object
parse('[]', true);    // object[]

// Often a union or a generic is simpler than overloads:
function len(x: string | unknown[]) { return x.length; }
```

**Tip:** Overloads are checked top to bottom; put the most specific first. If a union parameter works, prefer it.

---

### 8.3 Interview Questions

**Q1. How do you type a callback parameter?** ⭐
With a function type: `(cb: (err: Error | null, data?: string) => void)`. Use `void` as the return type if you don't use the callback's result.

**Q2. What are function overloads?**
Multiple call signatures for one function, followed by a single implementation. Callers get a precise return type for each argument combination. Use them when the return type depends on the arguments and generics or unions can't express it.

**Q3. How do you type `this` inside a function?**
Declare a fake first parameter named `this`: `function f(this: Window, ...)`. It's erased in the output, and TS will check that the function is called with the right `this`.

**Q4. Optional parameter vs default parameter?**
`x?: T` makes the parameter optional with type `T | undefined` inside. `x: T = value` is also optional for callers, but inside the function it's always `T`.

**Q5. Can you type a function with properties?**
Yes, with a call signature in an interface or type: `{ (n: number): string; cache: Map<number, string> }`.

---

## 9. Generics

**Interview priority:** ⭐⭐⭐

### 9.1 Why Generics?

**Interview priority:** ⭐⭐⭐

**Explanation**
**Generics** are type parameters: they let a function, interface or class work with **many types while keeping the relationship between input and output**. Without generics you choose between `any` (loses the type) and duplicates for each type.

```ts
// ❌ any: return type is lost
function firstAny(arr: any[]): any { return arr[0]; }
const a = firstAny([1, 2]);           // any

// ✅ generic: T is inferred from the argument
function first<T>(arr: T[]): T | undefined { return arr[0]; }
const n = first([1, 2]);              // number | undefined
const s = first(['a']);               // string | undefined
first<string>(['a']);                 // explicit type argument (rarely needed)

// Generic interfaces and types
interface ApiResponse<T> { data: T; status: number; error?: string }
type UserResponse = ApiResponse<User>;

async function getJSON<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json() as Promise<T>;    // caller-chosen T: unchecked at runtime!
}
const users = await getJSON<User[]>('/api/users');

// Generic class
class Stack<T> {
  private items: T[] = [];
  push(item: T) { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}
```

**Tip:** A generic used only once in a signature usually isn't needed. `function f<T>(x: T): void` is no better than `function f(x: unknown): void`.

---

### 9.2 Constraints, Defaults & Multiple Type Parameters

**Interview priority:** ⭐⭐⭐

**Explanation**

- **Constraints** (`T extends X`) limit which types are allowed, so you can safely use `X`'s members.
- **`K extends keyof T`** ties one type parameter to the keys of another: the most common generic pattern.
- **Defaults** (`T = string`) apply when the type isn't given or inferred.

```ts
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}
longest('abc', 'de');        // ✅ string
longest([1], [1, 2]);        // ✅ number[]
longest(10, 20);             // ❌ number has no length

function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { id: 1, name: 'Ana' };
getProp(user, 'name');       // string
getProp(user, 'email');      // ❌ '"email"' is not assignable to '"id" | "name"'

interface Paginated<T = unknown, M = { total: number }> { items: T[]; meta: M }
const page: Paginated<User> = { items: [], meta: { total: 0 } };

// Generic constraint with a default + NoInfer (TS 5.4)
function createFSM<S extends string>(states: S[], initial: NoInfer<S>) {}
createFSM(['idle', 'running'], 'stopped');   // ❌ 'stopped' isn't one of the states
```

**Scenario:** *"Write a typed `pluck(items, key)` that returns the values of a property."*

```ts
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map(item => item[key]);
}
pluck([{ id: 1, name: 'a' }], 'name');  // string[]
```

---

### 9.3 Interview Questions

**Q1. What are generics and why use them?** ⭐
Type parameters that let code work with many types while keeping type information, such as "returns the same type it receives". They give reusable, type-safe functions, components and data structures without falling back to `any`.

**Q2. What does `T extends keyof U` mean?** ⭐
`T` must be one of the property names of `U`. It's used to write functions like `get(obj, key)` whose return type is `U[T]`, the exact type of that property.

**Q3. What's a generic constraint?** ⭐
`T extends SomeType` restricts the types allowed for `T`, so you can use `SomeType`'s members inside the function, for example `T extends { length: number }` to read `.length`.

**Q4. Generics vs `any`?**
`any` throws type information away. Generics preserve it and link it: `identity<T>(x: T): T` returns the caller's exact type, while `identity(x: any): any` returns `any`.

**Q5. Can generic types have defaults?**
Yes: `interface Box<T = string>`. The default is used when the type isn't specified and can't be inferred. Defaults must come after required type parameters.

**Q6. Is `getJSON<User>(url)` type safe?**
Not really. The generic only tells TS what to believe; the actual JSON is never checked, so it's effectively a type assertion. Validate the response at runtime to make it safe.

**Q7. What does `NoInfer<T>` do?**
It stops TypeScript from using that position to infer `T`, so `T` is inferred only from the other arguments and this argument is checked against it. Added in TS 5.4.

---

## 10. Type Operators: keyof, typeof & Indexed Access

**Interview priority:** ⭐⭐⭐

### 10.1 `keyof` & `typeof`

**Interview priority:** ⭐⭐⭐

**Explanation**

- **`keyof T`**: union of `T`'s property names.
- **`typeof value`** (in a type position): the type of an existing **variable**. Lets you derive types from runtime values instead of writing them twice.

```ts
interface User { id: number; name: string; email: string }
type UserKey = keyof User;           // 'id' | 'name' | 'email'

const defaultSettings = { theme: 'dark', fontSize: 14, notifications: true };
type Settings = typeof defaultSettings;
// { theme: string; fontSize: number; notifications: boolean }
type SettingKey = keyof typeof defaultSettings;  // 'theme' | 'fontSize' | 'notifications'

function createUser() { return { id: 1, name: 'Ana' }; }
type CreatedUser = ReturnType<typeof createUser>;

// keyof an index signature
type Dict = { [k: string]: number };
type DK = keyof Dict;                // string | number (numeric keys are allowed too)
```

**Tip:** `typeof` in a type position is TypeScript's operator; in an expression it's JavaScript's runtime `typeof`. Same keyword, different worlds.

---

### 10.2 Indexed Access Types `T[K]`

**Interview priority:** ⭐⭐

**Explanation**
`T[K]` looks up the type of a property, just like indexing a value. Works with unions of keys, arrays (`T[number]`) and nested paths.

```ts
interface Order {
  id: string;
  customer: { name: string; address: { city: string } };
  items: { sku: string; qty: number }[];
  status: 'new' | 'paid' | 'shipped';
}

type Customer = Order['customer'];
type City = Order['customer']['address']['city'];  // string
type Item = Order['items'][number];                // { sku: string; qty: number }
type IdOrStatus = Order['id' | 'status'];          // string | 'new' | 'paid' | 'shipped' → string
type Values = Order[keyof Order];                  // union of all property types
```

**Scenario:** *"The API type is huge and generated; you need the type of one nested field for a component prop."* Use indexed access (`ApiOrder['items'][number]`) instead of copying the shape, so it stays in sync.

---

### 10.3 Interview Questions

**Q1. What does `keyof` do?** ⭐
Produces a union of an object type's keys as literal types: `keyof { a: 1; b: 2 }` is `'a' | 'b'`. It's the basis of type-safe property access and mapped types.

**Q2. What's the difference between `typeof` in TS types and JS?** ⭐
In an expression, `typeof x` is JavaScript and returns a string at runtime. In a type position, `type T = typeof x` is TypeScript and gives the compile-time type of the variable `x`.

**Q3. How do you get the type of an array's elements?**
Indexed access with `number`: `type Item = typeof arr[number]` or `Arr[number]`.

**Q4. What is `keyof typeof obj` used for?**
To get the union of a runtime object's keys, for example to type a function parameter that must be one of a config object's keys, without duplicating the list.

**Q5. How do you get the union of all value types of an object?**
`T[keyof T]`. For a const object: `(typeof obj)[keyof typeof obj]`, which is a common enum replacement ([16](#16-enums-vs-union-types-vs-const-objects)).

---

## 11. Utility Types

**Interview priority:** ⭐⭐⭐

### 11.1 Object Utility Types

**Interview priority:** ⭐⭐⭐

**Explanation**
Built-in helpers that transform object types:

| Utility | Result |
|---|---|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required |
| `Readonly<T>` | All properties `readonly` (shallow) |
| `Pick<T, K>` | Only keys `K` |
| `Omit<T, K>` | All keys except `K` |
| `Record<K, V>` | Object with keys `K` and values `V` |

```ts
interface User { id: number; name: string; email: string; password: string }

type UserUpdate = Partial<Omit<User, 'id'>>;        // everything optional except no id
function updateUser(id: number, changes: UserUpdate) {}
updateUser(1, { name: 'Bo' });

type PublicUser = Omit<User, 'password'>;
type Credentials = Pick<User, 'email' | 'password'>;
type FrozenUser = Readonly<User>;

type Role = 'admin' | 'editor' | 'viewer';
const permissions: Record<Role, string[]> = {
  admin: ['*'], editor: ['write'], viewer: ['read'],  // ❌ error if a role is missing
};
```

**Scenario:** *"A form has a draft state where every field may be empty, but the saved entity requires all fields."* Model the draft as `Partial<Entity>` and validate it into `Entity` before saving.

**Tip:** `Omit` doesn't check that the key exists (`Omit<User, 'typo'>` compiles). Some teams define a strict version: `type StrictOmit<T, K extends keyof T> = Omit<T, K>`.

---

### 11.2 Union & Function Utility Types

**Interview priority:** ⭐⭐⭐

| Utility | Result |
|---|---|
| `Exclude<U, X>` | Remove members of union `U` assignable to `X` |
| `Extract<U, X>` | Keep only members of `U` assignable to `X` |
| `NonNullable<T>` | Remove `null` and `undefined` |
| `ReturnType<F>` | Return type of a function type |
| `Parameters<F>` | Parameter types as a tuple |
| `ConstructorParameters<C>` / `InstanceType<C>` | For classes |
| `Awaited<T>` | Unwraps promises (recursively) |

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';
type Done = Extract<Status, 'success' | 'error'>;  // 'success' | 'error'
type Pending = Exclude<Status, Done>;              // 'idle' | 'loading'

type MaybeUser = User | null | undefined;
type DefiniteUser = NonNullable<MaybeUser>;        // User

async function fetchOrders(userId: number, page = 1) { return [] as Order[]; }
type FetchArgs = Parameters<typeof fetchOrders>;   // [userId: number, page?: number]
type Orders = Awaited<ReturnType<typeof fetchOrders>>; // Order[]

// Wrap a function while keeping its signature
function withLogging<F extends (...args: any[]) => any>(fn: F) {
  return (...args: Parameters<F>): ReturnType<F> => {
    console.log(args);
    return fn(...args);
  };
}
```

**Tip:** `Awaited<ReturnType<typeof fn>>` is the standard way to get the resolved type of an async function's result.

---

### 11.3 Interview Questions

**Q1. Name the utility types you use most.** ⭐
`Partial` for update payloads, `Pick`/`Omit` to derive API and view types, `Record` for dictionaries, `ReturnType`/`Parameters` to reuse function signatures, `Awaited` for async results, `NonNullable`, `Readonly`, and `Exclude`/`Extract` for unions.

**Q2. `Pick` vs `Omit`?** ⭐
`Pick<T, K>` keeps only the listed keys; `Omit<T, K>` keeps everything except them. Use whichever list is shorter and more stable. `Omit` doesn't verify that the keys exist.

**Q3. `Exclude` vs `Omit`?** ⭐
`Exclude` works on **unions** (removes members). `Omit` works on **object types** (removes properties). `Omit<T, K>` is implemented with `Pick<T, Exclude<keyof T, K>>`.

**Q4. How do you get the return type of an async function?**
`Awaited<ReturnType<typeof fn>>`. `ReturnType` alone gives `Promise<X>`.

**Q5. How do you type a partial update but keep the ID required?**
`Pick<User, 'id'> & Partial<Omit<User, 'id'>>`.

**Q6. What does `Record<K, V>` give you over an index signature?**
With a union of literal keys (`Record<'a' | 'b', number>`), every key is required, so you can't forget one. With `string` keys it's the same as an index signature.

---

## 12. Mapped Types

**Interview priority:** ⭐⭐

### 12.1 Mapped Type Basics & Modifiers

**Interview priority:** ⭐⭐

**Explanation**
A **mapped type** builds a new object type by looping over keys: `{ [K in Keys]: Type }`. Combined with `keyof T`, it transforms every property of `T`. Modifiers `readonly` and `?` can be added (`+`) or removed (`-`).

This is how `Partial`, `Required`, `Readonly`, `Pick` and `Record` are implemented.

```ts
type MyPartial<T>  = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };       // remove optional
type Mutable<T>    = { -readonly [K in keyof T]: T[K] }; // remove readonly
type Nullable<T>   = { [K in keyof T]: T[K] | null };

type FormErrors<T> = { [K in keyof T]?: string };
interface SignupForm { email: string; password: string; age: number }
const errors: FormErrors<SignupForm> = { email: 'Invalid email' };

type Flags<T> = { [K in keyof T]: boolean };
type Touched = Flags<SignupForm>;   // { email: boolean; password: boolean; age: boolean }
```

---

### 12.2 Key Remapping with `as`

**Interview priority:** ⭐

**Explanation**
Since TS 4.1, `as` inside a mapped type **renames or filters** keys. Returning `never` drops the key.

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
type UserGetters = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number }

// Keep only properties of a given type
type PickByType<T, V> = { [K in keyof T as T[K] extends V ? K : never]: T[K] };
type StringProps = PickByType<{ id: number; name: string; email: string }, string>;
// { name: string; email: string }
```

---

### 12.3 Interview Questions

**Q1. What is a mapped type?** ⭐
A type that creates a new object type by iterating over a set of keys, usually `keyof T`, and computing each property's type. `Partial`, `Readonly` and `Record` are mapped types.

**Q2. How would you implement `Partial` and `Readonly`?** ⭐
`type Partial<T> = { [K in keyof T]?: T[K] }` and `type Readonly<T> = { readonly [K in keyof T]: T[K] }`.

**Q3. What do `-?` and `-readonly` do?**
They remove the optional and readonly modifiers from each property. `Required<T>` uses `-?`.

**Q4. What is key remapping?**
Using `as` in a mapped type to rename keys (often with template literal types, like `get${Capitalize<K>}`) or filter them out by mapping to `never`.

**Q5. How do you create a type with only the function properties of `T`?**
`{ [K in keyof T as T[K] extends (...args: any[]) => any ? K : never]: T[K] }`.

---

## 13. Conditional Types & infer

**Interview priority:** ⭐⭐

### 13.1 Conditional Type Basics

**Interview priority:** ⭐⭐

**Explanation**
A **conditional type** chooses a type based on a condition: `T extends U ? X : Y`, the type-level version of a ternary. "`extends`" here means "is assignable to".

```ts
type IsString<T> = T extends string ? true : false;
type A = IsString<'hi'>;   // true
type B = IsString<42>;     // false

// Real use: API returns depend on input type
type ApiResult<T> = T extends 'list' ? User[] : T extends 'detail' ? User : never;
function api<T extends 'list' | 'detail'>(kind: T): Promise<ApiResult<T>> {
  return fetch(`/api/${kind}`).then(r => r.json());
}
const list = await api('list');   // User[]
```

---

### 13.2 Distributive Conditional Types

**Interview priority:** ⭐⭐

**Explanation**
When the checked type is a **bare type parameter** and you pass a **union**, the conditional type is applied to **each member separately** and the results are unioned. This is how `Exclude` and `Extract` work. Wrap both sides in brackets `[T]` to turn distribution off.

```ts
type MyExclude<T, U> = T extends U ? never : T;
type R = MyExclude<'a' | 'b' | 'c', 'a'>;
// = ('a' extends 'a' ? never : 'a') | ('b' extends 'a' ? never : 'b') | ('c' ...)
// = 'b' | 'c'

type ToArray<T> = T extends any ? T[] : never;
type D = ToArray<string | number>;      // string[] | number[]   (distributed)

type ToArrayND<T> = [T] extends [any] ? T[] : never;
type ND = ToArrayND<string | number>;   // (string | number)[]   (not distributed)

// never is an empty union, so distribution over it gives never
type N = ToArray<never>;                // never
```

**Tip:** The `IsNever<T>` check must be written as `[T] extends [never]`; the naive `T extends never` distributes over an empty union and returns `never` instead of `true`.

---

### 13.3 The `infer` Keyword

**Interview priority:** ⭐⭐

**Explanation**
`infer X` inside the `extends` clause **captures part of a type** into a new type variable you can use in the true branch. It's how `ReturnType`, `Parameters` and `Awaited` are built.

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type MyParameters<T> = T extends (...args: infer P) => any ? P : never;
type ElementType<T> = T extends (infer E)[] ? E : T;
type UnwrapPromise<T> = T extends Promise<infer V> ? UnwrapPromise<V> : T; // recursive

type First<T extends any[]> = T extends [infer F, ...any[]] ? F : never;
type Last<T extends any[]> = T extends [...any[], infer L] ? L : never;

type R1 = MyReturnType<() => Promise<number>>;  // Promise<number>
type E1 = ElementType<string[]>;                 // string
type F1 = First<[1, 2, 3]>;                      // 1

// infer with constraint (TS 4.7)
type FirstString<T> = T extends [infer S extends string, ...unknown[]] ? S : never;
```

---

### 13.4 Interview Questions

**Q1. What is a conditional type?** ⭐
A type of the form `T extends U ? X : Y` that picks `X` if `T` is assignable to `U`, otherwise `Y`. It lets types depend on other types, like a ternary at the type level.

**Q2. What is the `infer` keyword?** ⭐
It declares a type variable inside a conditional type's `extends` clause, letting you extract part of a type: the return type of a function, the element type of an array, or the value inside a promise.

**Q3. What are distributive conditional types?** ⭐
When a conditional type checks a naked type parameter and receives a union, it runs once per union member and unions the results. `Exclude<'a' | 'b', 'a'>` gives `'b'` this way. Wrapping in `[T]` disables it.

**Q4. Implement `ReturnType`.**
`type ReturnType<T extends (...args: any) => any> = T extends (...args: any) => infer R ? R : any;`

**Q5. Implement a recursive `Awaited`.**
`type MyAwaited<T> = T extends PromiseLike<infer V> ? MyAwaited<V> : T;`. It keeps unwrapping until the type isn't a promise.

**Q6. Why does `IsNever<never>` return `never` instead of `true` when written as `T extends never ? true : false`?**
`never` is an empty union, and distribution over an empty union produces `never`. Write `[T] extends [never] ? true : false`.

---

## 14. Template Literal Types

**Interview priority:** ⭐

### 14.1 Building String Types

**Interview priority:** ⭐

**Explanation**
Template literal types build string literal types with the same backtick syntax as JavaScript. With unions they produce every combination. Built-in helpers: `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`.

```ts
type Size = 'sm' | 'md' | 'lg';
type Color = 'red' | 'blue';
type ButtonClass = `btn-${Size}-${Color}`;   // 6 combinations

type EventName<T extends string> = `on${Capitalize<T>}`;
type Click = EventName<'click'>;             // 'onClick'

type CssVar = `--${string}`;
const v: CssVar = '--primary';               // ✅
const bad: CssVar = 'primary';               // ❌

// Parse strings with infer
type RouteParams<S extends string> =
  S extends `${string}:${infer P}/${infer Rest}` ? P | RouteParams<`/${Rest}`>
  : S extends `${string}:${infer P}` ? P
  : never;
type P = RouteParams<'/users/:userId/posts/:postId'>;  // 'userId' | 'postId'
```

**Tip:** The route-params example is how typed routers (TanStack Router, Hono) infer parameter names from path strings.

---

### 14.2 Interview Questions

**Q1. What are template literal types?**
String literal types built with backtick syntax, like `` `on${Capitalize<E>}` ``. Combined with unions they generate all combinations, and with `infer` they can parse strings at the type level.

**Q2. How would you type event handler names from event names?**
`` type Handlers<E extends string> = { [K in E as `on${Capitalize<K>}`]: () => void } ``.

**Q3. What intrinsic string types exist?**
`Uppercase`, `Lowercase`, `Capitalize` and `Uncapitalize`, which transform string literal types.

**Q4. How do typed routers extract `:id` params from a path?**
Recursive conditional types with template literal patterns and `infer` split the path string at `:` and `/`, collecting each param name into a union.

**Q5. What's the risk of large template literal unions?**
Combinations multiply (3 × 3 × 3 …), which slows the compiler and can hit the union size limit (around 100,000 members). Keep the inputs small.

---

## 15. Classes in TypeScript

**Interview priority:** ⭐⭐

### 15.1 Access Modifiers, Parameter Properties & `#private`

**Interview priority:** ⭐⭐⭐

**Explanation**
TypeScript adds compile-time **access modifiers** to JavaScript classes:

- `public` (default): accessible anywhere.
- `protected`: the class and its subclasses.
- `private`: only inside the class, **at compile time only**. At runtime the property is a normal property, reachable with `obj['secret']` or from plain JavaScript.
- `#field`: JavaScript's **runtime-enforced** private field.
- `readonly`: assign only in the declaration or constructor.
- **Parameter properties**: `constructor(private repo: Repo)` declares and assigns a field in one go (it generates code, so type-strip-only tools reject it).

```ts
class Account {
  static count = 0;
  #pin: string;                                  // runtime private
  protected history: number[] = [];

  constructor(
    public readonly id: string,                  // parameter property
    private balance: number,                     // compile-time private
    pin: string,
  ) {
    this.#pin = pin;
    Account.count++;
  }

  deposit(amount: number): void {
    this.balance += amount;
    this.history.push(amount);
  }
}

const acc = new Account('a1', 100, '1234');
acc.balance;          // ❌ compile error…
(acc as any).balance; // …but 100 at runtime
acc.id = 'x';         // ❌ readonly
```

**Tip:** Use `#private` when privacy must hold at runtime (libraries, security-sensitive state); use `private` when compile-time encapsulation is enough.

---

### 15.2 Abstract Classes, `implements` & `override`

**Interview priority:** ⭐⭐

**Explanation**

- **Abstract classes** can't be instantiated; they can contain implemented methods **and** abstract ones that subclasses must implement.
- **Interfaces** only describe shape; `implements` checks the class matches but adds nothing.
- `override` (with `noImplicitOverride`) marks methods that override a parent method, catching typos and removed parent methods.

```ts
abstract class Shape {
  constructor(public name: string) {}
  abstract area(): number;                         // must be implemented
  describe() { return `${this.name}: ${this.area().toFixed(2)}`; }  // shared logic
}

interface Serializable { toJSON(): string }

class Circle extends Shape implements Serializable {
  constructor(private r: number) { super('circle'); }
  override area() { return Math.PI * this.r ** 2; }
  toJSON() { return JSON.stringify({ r: this.r }); }
}

new Shape('x');   // ❌ cannot create an instance of an abstract class
```

| | Abstract class | Interface |
|---|---|---|
| Implementation code | ✅ | ❌ |
| Constructor & fields | ✅ | ❌ |
| Multiple per class | ❌ (single `extends`) | ✅ (many `implements`) |
| Exists at runtime | ✅ (it's a JS class) | ❌ (erased) |

---

### 15.3 Interview Questions

**Q1. `private` vs `#private`?** ⭐
`private` is a TypeScript check only; at runtime it's a normal property, visible to JavaScript and via `as any`. `#private` is a JavaScript feature enforced by the engine, so it's truly inaccessible from outside the class.

**Q2. Abstract class vs interface?** ⭐
An abstract class can contain shared implementation, fields and constructors, exists at runtime and is extended once. An interface is only a compile-time shape, has no implementation, and a class can implement many.

**Q3. What are parameter properties?**
Constructor parameters with a modifier (`public`, `private`, `protected`, `readonly`) that automatically become class fields. They save boilerplate but generate code, so `erasableSyntaxOnly` and type-strip-only runtimes don't allow them.

**Q4. What does the `override` keyword do?**
It marks a method as overriding a base-class method. With `noImplicitOverride`, overriding without it is an error, and using it when the base method doesn't exist is an error, which catches renames and typos.

**Q5. `protected` vs `private`?**
`private` members are only accessible inside the declaring class. `protected` members are also accessible in subclasses.

---

## 16. Enums vs Union Types vs const Objects

**Interview priority:** ⭐⭐

### 16.1 Numeric, String & const Enums

**Interview priority:** ⭐⭐

**Explanation**
An **enum** is a named set of constants. Unlike most TS features, enums **generate runtime code**.

- **Numeric enums** auto-increment from 0 and create a **reverse mapping** (`Dir[0] === 'Up'`). They also accept any number, which is unsafe in older TS versions.
- **String enums** have no reverse mapping and are clearer in logs.
- **`const enum`** values are inlined and leave no object behind, but they break with isolated per-file compilation (Babel, esbuild, `isolatedModules`).

```ts
enum Direction { Up, Down, Left, Right }       // 0, 1, 2, 3
Direction.Up;          // 0
Direction[0];          // 'Up' (reverse mapping)

enum Status { Active = 'ACTIVE', Banned = 'BANNED' }

// Compiled output of a string enum:
// var Status; (function (Status) { Status["Active"] = "ACTIVE"; ... })(Status || (Status = {}));

// Enums are nominal-ish: a matching string literal isn't accepted
function setStatus(s: Status) {}
setStatus('ACTIVE');    // ❌ Argument of type '"ACTIVE"' is not assignable to 'Status'
setStatus(Status.Active); // ✅
```

---

### 16.2 The Modern Alternative: Unions & `as const` Objects

**Interview priority:** ⭐⭐⭐

**Explanation**
Many teams avoid enums and use either a **union of string literals** or an **`as const` object** with a derived union type. Both are just JavaScript, erase cleanly, and accept plain string values.

```ts
// Option 1: union of literals (no runtime object)
type Status = 'active' | 'banned';

// Option 2: const object + derived type (runtime values AND a type)
const Status = {
  Active: 'active',
  Banned: 'banned',
} as const;
type Status = (typeof Status)[keyof typeof Status];   // 'active' | 'banned'

function setStatus(s: Status) {}
setStatus(Status.Active);   // ✅
setStatus('banned');        // ✅ plain strings work too
Object.values(Status);      // iterate at runtime
```

| | `enum` | Literal union | `as const` object |
|---|---|---|---|
| Runtime object | Yes | No | Yes |
| Accepts raw string values | No | Yes | Yes |
| Works with type-strip-only tools | No | Yes | Yes |
| Iterate values | Yes (numeric: includes reverse keys) | No | `Object.values` |
| Bundle cost | Small IIFE | None | Small object |

**Scenario:** *"A team wants enums for API status codes."* Recommend an `as const` object: values match the JSON from the API without conversion, it's tree-shakable, and it works with any build tool. Use enums only if the codebase already standardised on them.

---

### 16.3 Interview Questions

**Q1. What's the difference between a numeric and a string enum?** ⭐
Numeric enums auto-increment and generate a reverse mapping from number to name. String enums need explicit values, have no reverse mapping and are easier to read in logs and payloads.

**Q2. Why do some teams avoid enums?** ⭐
They generate runtime code (unlike the rest of TS), don't work with type-strip-only tools or `erasableSyntaxOnly`, `const enum` breaks with isolated compilation, and they don't accept matching raw strings from APIs. Literal unions or `as const` objects do the same job with plain JavaScript.

**Q3. What is a `const enum`?**
An enum whose uses are replaced with the literal values at compile time, leaving no runtime object. It requires whole-program compilation, so it's discouraged with `isolatedModules`, Babel or esbuild, and in published libraries.

**Q4. How do you get a union type from an `as const` object?**
`type Values = (typeof obj)[keyof typeof obj]`.

**Q5. What is a reverse mapping?**
For numeric enums, the compiled object maps both name → value and value → name, so `Direction[0]` is `'Up'`. That's why `Object.keys` on a numeric enum returns both names and numbers.

---

## 17. Type Assertions, Non-Null, satisfies & as const

**Interview priority:** ⭐⭐

### 17.1 `as` Assertions & the Non-Null `!`

**Interview priority:** ⭐⭐⭐

**Explanation**
A **type assertion** (`value as Type`) tells the compiler "trust me". It does **no runtime conversion or check**. TS only allows assertions between types that overlap; anything else needs `as unknown as T` (a red flag). The **non-null assertion** `x!` removes `null | undefined` from the type.

```ts
const input = document.getElementById('email') as HTMLInputElement;
input.value;                       // OK if the element really is an input…

const root = document.getElementById('root')!;  // asserts not null

const n = 'hello' as number;       // ❌ types don't sufficiently overlap
const forced = 'hello' as unknown as number;    // compiles, completely wrong

// Prefer narrowing when possible
const el = document.querySelector('#email');
if (el instanceof HTMLInputElement) el.value;   // checked at runtime
```

**Tip:** Every `as` and `!` is a place where a runtime bug can hide. In reviews, ask whether narrowing or a type guard could replace it.

---

### 17.2 `satisfies` (TS 4.9)

**Interview priority:** ⭐⭐⭐

**Explanation**
`satisfies` **checks** that a value matches a type **without changing** the inferred type. An annotation (`: Type`) widens the variable to the annotated type and loses specific information; `satisfies` keeps it.

```ts
type Theme = Record<'primary' | 'secondary', string | [number, number, number]>;

// Annotation: checks, but widens every value to the union
const t1: Theme = { primary: '#06f', secondary: [255, 0, 0] };
t1.primary.toUpperCase();          // ❌ string | [number, number, number]

// satisfies: checks AND keeps exact types
const t2 = { primary: '#06f', secondary: [255, 0, 0] } satisfies Theme;
t2.primary.toUpperCase();          // ✅ string
t2.secondary[0];                   // ✅ number

// Typos and missing keys are still caught
const t3 = { primay: '#06f', secondary: '#000' } satisfies Theme; // ❌

// Common combo: exact literal types + shape check
const routes = {
  home: '/',
  user: '/users/:id',
} as const satisfies Record<string, `/${string}`>;
```

| | `: Type` annotation | `as Type` assertion | `satisfies Type` |
|---|---|---|---|
| Checks the value | ✅ | Weakly | ✅ |
| Resulting type | `Type` (widened) | `Type` (forced) | The value's own inferred type |
| Safe | ✅ | ❌ | ✅ |

---

### 17.3 Interview Questions

**Q1. What's the difference between `as` and `satisfies`?** ⭐
`as` overrides the type the compiler sees with little checking, and is unsafe. `satisfies` validates that the value conforms to a type but keeps the more specific inferred type. Prefer `satisfies` for config objects and lookup tables.

**Q2. Does a type assertion convert the value?** ⭐
No. It's erased at compile time. `'5' as unknown as number` is still the string `'5'` at runtime. Use `Number()` to convert.

**Q3. What does the non-null assertion `!` do, and when is it OK?**
It removes `null` and `undefined` from a type without checking. It's acceptable when you have knowledge TS can't see (an element that's always in the HTML), but an explicit check or an assertion function is safer.

**Q4. Annotation vs `satisfies`?**
An annotation makes the variable's type exactly the annotated type, losing literal and specific information. `satisfies` checks against the type but leaves the inferred type in place, so autocomplete and narrowing keep working.

**Q5. When would you use `as const satisfies`?**
When you want literal, readonly types (from `as const`) and also a compile-time check that the object matches a shape, such as a routes table or a design-token map.

**Q6. What is a double assertion (`as unknown as T`) and why is it a red flag?**
It forces any type to any other by going through `unknown`. It bypasses all checking, so it usually hides a real type mismatch.

---

## 18. Type Compatibility: Structural Typing & Variance

**Interview priority:** ⭐⭐

### 18.1 Assignability Rules

**Interview priority:** ⭐⭐

**Explanation**
`A` is **assignable** to `B` if `A` has **at least** everything `B` requires. Extra properties are fine (except for fresh object literals). Think "a subtype has more properties but represents fewer values".

```ts
interface Named { name: string }
interface Person { name: string; age: number }

let named: Named;
const person: Person = { name: 'Ana', age: 30 };
named = person;        // ✅ Person has everything Named needs
// person = named;     // ❌ missing age

// Functions: fewer parameters are fine
type Handler = (e: Event, extra: string) => void;
const h: Handler = (e) => {};   // ✅ ignoring arguments is allowed
```

---

### 18.2 Excess Property Checks

**Interview priority:** ⭐⭐

**Explanation**
When you pass or assign a **fresh object literal** directly to a typed target, TS reports **unknown properties**, because they're probably typos. Objects that come from a variable aren't checked this way (structural typing applies).

```ts
interface Options { color?: string; width?: number }
function draw(o: Options) {}

draw({ colour: 'red' });              // ❌ 'colour' does not exist; did you mean 'color'?

const opts = { colour: 'red', width: 2 };
draw(opts);                           // ✅ not fresh: the extra 'colour' is allowed

const opts2 = { colour: 'red' };
draw(opts2);                          // ❌ weak type check: no properties in common with Options
```

**Tip:** "Weak types" (all-optional properties) get an extra check: an object with **no** overlapping properties is rejected even if it isn't fresh.

---

### 18.3 Variance: Covariance & Contravariance

**Interview priority:** ⭐

**Explanation**
**Variance** describes how subtyping of parts affects subtyping of the whole. With `Dog` a subtype of `Animal`:

- **Covariant** (same direction): `Dog[]` assignable to `Animal[]`; return types: `() => Dog` assignable to `() => Animal`.
- **Contravariant** (opposite direction): **parameters**: `(a: Animal) => void` is assignable to `(d: Dog) => void`, because a function that handles any animal can handle a dog.
- With `strictFunctionTypes`, function-type **properties** are checked contravariantly, but **method** syntax stays **bivariant** (for compatibility), which is unsound.

```ts
class Animal { name = '' }
class Dog extends Animal { bark() {} }

let handleAnimal = (a: Animal) => {};
let handleDog = (d: Dog) => d.bark();

handleDog = handleAnimal;   // ✅ contravariant parameters
handleAnimal = handleDog;   // ❌ with strictFunctionTypes: would call bark() on a Cat

// Arrays are covariant, which is technically unsound:
const dogs: Dog[] = [];
const animals: Animal[] = dogs;
animals.push(new Animal());  // compiles; dogs now contains a non-Dog

// Explicit variance annotations (TS 4.7) for generic types
interface Producer<out T> { get(): T }
interface Consumer<in T> { accept(value: T): void }
```

**Tip:** Prefer function-property syntax (`onChange: (v: T) => void`) over method syntax (`onChange(v: T): void`) in interfaces to get the stricter check.

---

### 18.4 Interview Questions

**Q1. When is one type assignable to another?** ⭐
When it has at least all the required members of the target with compatible types. Extra members are allowed, so a `Person` with `name` and `age` is assignable to `{ name: string }`.

**Q2. What is an excess property check?** ⭐
When a fresh object literal is assigned directly to a typed variable or parameter, TS reports properties the target doesn't declare, to catch typos. It doesn't apply to objects stored in a variable first.

**Q3. What are covariance and contravariance?**
Covariance: the whole varies in the same direction as its part (arrays, return types). Contravariance: the opposite direction (function parameters). A function accepting `Animal` can be used where one accepting `Dog` is expected, not the reverse.

**Q4. Why are method parameters bivariant in TypeScript?**
For backwards compatibility: lots of existing code (like DOM event types and array methods) relies on it. `strictFunctionTypes` only applies to function-type properties, so method syntax stays bivariant and slightly unsafe.

**Q5. Why can a function with fewer parameters be passed where more are expected?**
Ignoring extra arguments is normal in JavaScript (`arr.forEach(x => ...)` ignores index and array), so TS allows it. The opposite, requiring more parameters than will be passed, is an error.

---

## 19. Modules, Declaration Files & Augmentation

**Interview priority:** ⭐⭐

### 19.1 Modules, `import type` & Module Resolution

**Interview priority:** ⭐⭐

**Explanation**
A file with a top-level `import` or `export` is a **module** (its own scope); otherwise it's a **global script**. TypeScript follows ES module syntax.

- **`import type`** imports only types, guaranteed to be erased. `verbatimModuleSyntax` makes TS keep or drop imports exactly as written, so you must use `import type` for type-only imports. This keeps type-strip-only tools correct.
- **Module resolution** (`moduleResolution`): `bundler` for Vite/webpack apps, `nodenext` for Node packages (requires file extensions in relative imports for ESM).
- **Path aliases** (`paths` in tsconfig) only affect type checking; the bundler or runtime must be configured to match.

```ts
import type { User } from './types';          // erased entirely
import { fetchUser, type Order } from './api'; // inline type modifier

export type { User };
export default class Repo {}
```

**Tip:** `namespace` is legacy for application code; ES modules replaced it. You'll still see `declare namespace` in `.d.ts` files.

---

### 19.2 Declaration Files (`.d.ts`) & `@types`

**Interview priority:** ⭐⭐

**Explanation**
A **`.d.ts` file** contains only type information, no implementation. It describes the shape of JavaScript code.

- Libraries written in TS ship their own (`"types"` in package.json).
- Others get community types from **DefinitelyTyped**: `npm i -D @types/lodash`.
- `declare` tells TS something exists without implementing it.
- `declaration: true` makes `tsc` generate `.d.ts` files for your library.

```ts
// global.d.ts
declare const __APP_VERSION__: string;          // injected by the bundler

// Untyped JS package
declare module 'legacy-charts' {
  export function render(el: HTMLElement, data: number[]): void;
}

// Non-code imports
declare module '*.svg' {
  const url: string;
  export default url;
}
declare module '*.module.css' {
  const classes: Record<string, string>;
  export default classes;
}
```

**Scenario:** *"A package has no types and TS errors with 'Could not find a declaration file'."* Check for `@types/pkg`; if none exists, add a `declare module 'pkg'` with the parts you use (or a one-line `declare module 'pkg';`, which makes it `any`, as a temporary fix).

---

### 19.3 Module Augmentation & Global Declarations

**Interview priority:** ⭐⭐

**Explanation**
**Augmentation** adds to existing types from other modules or the global scope, using interface declaration merging ([5.1](#51-interface-vs-type-the-differences)).

```ts
// Add `user` to Express's Request
import 'express';
declare module 'express-serve-static-core' {
  interface Request { user?: { id: string; role: 'admin' | 'user' } }
}

// Add a property to window (inside a module file, use declare global)
export {};
declare global {
  interface Window { dataLayer: unknown[] }
}
window.dataLayer.push({ event: 'signup' });

// Extend a library's theme type (styled-components / MUI style)
declare module 'styled-components' {
  export interface DefaultTheme { colors: { primary: string } }
}
```

---

### 19.4 Interview Questions

**Q1. What is a `.d.ts` file?** ⭐
A declaration file with only type information describing JavaScript code: function signatures, module shapes, globals. It lets TS type-check code that uses plain JS libraries. Libraries ship them, or you get them from `@types`.

**Q2. What is DefinitelyTyped?** ⭐
The community repository of type definitions for JavaScript libraries that don't ship their own, published to npm as `@types/<package>`.

**Q3. What does `declare` do?**
It tells TS that something exists at runtime (a variable, function, module or global) without providing an implementation. It produces no JavaScript.

**Q4. How do you add a custom property to `Window` or Express's `Request`?**
Module augmentation: reopen the interface with `declare global { interface Window { ... } }` or `declare module 'express-serve-static-core' { interface Request { ... } }`. Declaration merging adds the fields.

**Q5. What is `import type` and why use it?**
An import that's only for types and is always erased. It avoids accidental runtime imports and circular dependencies, and it's required with `verbatimModuleSyntax`, which keeps output correct for tools that compile one file at a time.

**Q6. How do you import a CSS module or SVG in TypeScript?**
Add a wildcard module declaration such as `declare module '*.svg' { const src: string; export default src; }`. Vite and Next.js ship these declarations already.

---

## 20. tsconfig & Strict Mode

**Interview priority:** ⭐⭐

### 20.1 The Options That Matter

**Interview priority:** ⭐⭐

**Explanation**
`"strict": true` turns on a family of checks; it's the default for new projects and should stay on.

| Option | What it does |
|---|---|
| `strict` | Enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict`, `useUnknownInCatchVariables` |
| `noUncheckedIndexedAccess` | Index access results also include `undefined` |
| `exactOptionalPropertyTypes` | `x?: T` doesn't accept an explicit `undefined` |
| `noImplicitOverride` | Requires `override` keyword |
| `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters` | Hygiene |
| `target` | Which JS version to emit (e.g. `ES2022`) |
| `lib` | Which built-in APIs are typed (`DOM`, `ES2024`…) |
| `module` / `moduleResolution` | `ESNext` + `bundler` for apps, `NodeNext` for Node packages |
| `isolatedModules` / `verbatimModuleSyntax` | Safe for per-file compilers (esbuild, SWC, Babel) |
| `noEmit` | Only type-check (bundler does the build) |
| `declaration`, `sourceMap` | Emit `.d.ts` / source maps |
| `skipLibCheck` | Skip checking `.d.ts` in `node_modules` (faster builds) |
| `paths`, `baseUrl` | Import aliases (`@/components`) |
| `composite` + project `references` | Split a monorepo into incrementally built projects |

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "skipLibCheck": true,
    "jsx": "react-jsx",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

**Scenario:** *"You're migrating a large JavaScript codebase to TypeScript."* Start with `allowJs` + `checkJs: false`, rename files gradually from `.js` to `.ts` (leaf modules first), keep `strict` on for new files (or enable strict flags one by one), track `any` usage with a lint rule, and add types at the API boundary early.

---

### 20.2 Interview Questions

**Q1. What does `strict: true` enable?** ⭐
A group of checks: `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict` and `useUnknownInCatchVariables`. New strict flags added in future TS versions are also included automatically.

**Q2. What is `noImplicitAny`?** ⭐
It reports an error wherever TS would silently fall back to `any`, most often on unannotated function parameters.

**Q3. `target` vs `lib`?**
`target` decides which JavaScript syntax the output uses (downlevelling newer syntax). `lib` decides which built-in APIs TypeScript knows about (for example `DOM` or `ES2024` methods). Neither adds polyfills.

**Q4. What is `skipLibCheck` and is it safe?**
It skips type-checking `.d.ts` files, mainly in `node_modules`. It speeds up builds and avoids errors from conflicting third-party types; your own code is still fully checked. Most projects enable it.

**Q5. How would you migrate a JS project to TS?**
Add a tsconfig with `allowJs`, convert files incrementally starting from leaf utilities, type module boundaries and API responses first, turn on strict flags progressively, and forbid new `any` through lint rules. Don't pause feature work for a big-bang rewrite.

**Q6. What is `isolatedModules`?**
It reports code that can't be compiled one file at a time (like re-exporting a type without `export type`, or `const enum` across files), so that esbuild, SWC and Babel produce correct output.

---

## 21. Decorators

**Interview priority:** ⭐

### 21.1 Standard vs Legacy Decorators

**Interview priority:** ⭐

**Explanation**
A **decorator** is a function applied with `@` to a class, method, accessor or field to add behaviour or metadata. There are two versions:

- **Legacy/experimental** (`experimentalDecorators`): used by Angular, NestJS, TypeORM; supports parameter decorators and `emitDecoratorMetadata`.
- **Standard (TC39) decorators**, supported since TS 5.0 without a flag: different signature (`(value, context)`), no parameter decorators.

```ts
// Standard decorator: log method calls
function log<This, Args extends unknown[], R>(
  target: (this: This, ...args: Args) => R,
  context: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => R>,
) {
  return function (this: This, ...args: Args): R {
    console.log(`→ ${String(context.name)}`, args);
    return target.call(this, ...args);
  };
}

class PaymentService {
  @log
  charge(amount: number) { return `charged ${amount}`; }
}

// Legacy style seen in NestJS / Angular
// @Injectable()
// export class UsersService { constructor(@Inject(REPO) private repo: Repo) {} }
```

---

### 21.2 Interview Questions

**Q1. What is a decorator?**
A function applied with `@` syntax to a class or class member that can wrap, replace or annotate it. Common uses: dependency injection, logging, validation, routing and ORM mappings.

**Q2. What's the difference between legacy and standard decorators?**
Legacy decorators (`experimentalDecorators`) have a `(target, key, descriptor)` signature, support parameter decorators and metadata emission, and are used by Angular and NestJS. Standard decorators (TS 5.0+) follow the TC39 spec with a `(value, context)` signature and don't support parameter decorators.

**Q3. Do decorators run at runtime?**
Yes. They're JavaScript functions executed when the class is defined, unlike most TypeScript features, which are erased.

**Q4. How does NestJS dependency injection know what to inject?**
Legacy decorators plus `emitDecoratorMetadata` make TS emit the constructor parameter types as runtime metadata (`design:paramtypes`), which the DI container reads with `reflect-metadata`.

**Q5. Write a method decorator that measures execution time.**
Wrap the original method: record `performance.now()` before calling `target.call(this, ...args)`, log the difference after, and return the result. The structure is the same as the `log` decorator above.

---

## 22. Real-World Patterns

**Interview priority:** ⭐⭐

### 22.1 Branded (Nominal) Types

**Interview priority:** ⭐⭐

**Explanation**
Structural typing treats all `string`s alike. A **brand** is a phantom property that exists only in the type, making otherwise identical types incompatible. Create branded values only through a validating function.

```ts
type Brand<T, B extends string> = T & { readonly __brand: B };

type UserId = Brand<string, 'UserId'>;
type OrderId = Brand<string, 'OrderId'>;
type Email = Brand<string, 'Email'>;

const toUserId = (s: string) => s as UserId;
function toEmail(s: string): Email {
  if (!/^\S+@\S+$/.test(s)) throw new Error('Invalid email');
  return s as Email;
}

function getOrder(id: OrderId) {}
const uid = toUserId('u_1');
getOrder(uid);               // ❌ UserId is not assignable to OrderId
getOrder('o_1');             // ❌ plain string rejected too
```

**Tip:** Brands are great for IDs, validated strings (emails, URLs) and units (`Meters` vs `Feet`). The brand costs nothing at runtime.

---

### 22.2 Runtime Validation with Zod

**Interview priority:** ⭐⭐⭐

**Explanation**
Types are erased, so data from outside (APIs, forms, env vars, `localStorage`) must be **validated at runtime**. Schema libraries like **Zod** (or Valibot, ArkType) define the schema once and **infer the TypeScript type from it**, so the runtime check and the static type can't drift apart.

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.number().int(),
  name: z.string().min(1),
  email: z.string().email(),
  role: z.enum(['admin', 'user']).default('user'),
});

type User = z.infer<typeof UserSchema>;   // derived type, no duplication

async function getUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  const json: unknown = await res.json();
  return UserSchema.parse(json);          // throws with details if the shape is wrong
}

const result = UserSchema.safeParse(formData);
if (!result.success) showErrors(result.error.issues);

// Validate env vars at startup
const Env = z.object({ API_URL: z.string().url(), PORT: z.coerce.number() });
export const env = Env.parse(process.env);
```

**Scenario:** *"The backend renamed a field and the frontend crashed in production with 'undefined is not a function'."* Validate responses at the boundary: the error would have been a clear schema error at the fetch, not a crash deep in the UI. Alternatively, generate types from an OpenAPI or GraphQL schema so the mismatch fails the build.

---

### 22.3 Typing API Layers & Result Types

**Interview priority:** ⭐⭐

**Explanation**
Common patterns for typed data layers:

- Generate types from the API contract (OpenAPI → `openapi-typescript`, GraphQL codegen, tRPC for end-to-end TS).
- Return a **Result** union instead of throwing, so callers must handle errors.
- Type an endpoint map once and derive request and response types from it.

```ts
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

async function safeFetch<T>(url: string, schema: z.ZodType<T>): Promise<Result<T>> {
  try {
    const res = await fetch(url);
    if (!res.ok) return { ok: false, error: new Error(`HTTP ${res.status}`) };
    return { ok: true, value: schema.parse(await res.json()) };
  } catch (e) {
    return { ok: false, error: e instanceof Error ? e : new Error(String(e)) };
  }
}

const r = await safeFetch('/api/me', UserSchema);
if (r.ok) console.log(r.value.name); else console.error(r.error.message);

// Endpoint map → typed client
interface Endpoints {
  'GET /users': { response: User[] };
  'GET /users/:id': { params: { id: number }; response: User };
  'POST /users': { body: Omit<User, 'id'>; response: User };
}
declare function api<K extends keyof Endpoints>(
  route: K,
  options: Omit<Endpoints[K], 'response'>,
): Promise<Endpoints[K]['response']>;

const created = await api('POST /users', { body: { name: 'Ana', email: 'a@x.io', role: 'user' } });
```

---

### 22.4 Interview Questions

**Q1. How do you ensure API responses match your TypeScript types?** ⭐
Validate at runtime at the boundary (Zod, Valibot) and infer the types from the schema, or generate types from the API contract (OpenAPI, GraphQL codegen) so changes break the build. Casting with `as` only hides the problem.

**Q2. What are branded types?** ⭐
Types made nominal by intersecting with a phantom property, like `string & { __brand: 'UserId' }`. They prevent mixing up structurally identical values such as different ID types, with zero runtime cost.

**Q3. What does `z.infer` do?**
It derives a TypeScript type from a Zod schema, so you define the shape once and get both runtime validation and the static type.

**Q4. Why use a Result type instead of throwing?**
Thrown errors aren't part of a function's type, so callers can forget to handle them. A `Result` discriminated union forces the caller to check `ok` before accessing the value.

**Q5. What is tRPC and how does it relate to TypeScript?**
A framework where the client imports the server router's **types** directly, giving end-to-end type safety for API calls without code generation. It works when both sides are TypeScript in the same repo.

---

## 23. TypeScript with React

**Interview priority:** ⭐⭐

> More depth in section 16 of the [React guide](../ReactJS/React-Complete-Topic-Guide.md).

### 23.1 Typing Props, State, Events & Refs

**Interview priority:** ⭐⭐⭐

**Explanation**

```tsx
import { useState, useRef, type ReactNode, type ComponentProps } from 'react';

// Props: children as ReactNode
interface CardProps {
  title: string;
  variant?: 'primary' | 'ghost';
  children: ReactNode;
  onClose?: () => void;
}
function Card({ title, variant = 'primary', children, onClose }: CardProps) {
  return <section className={variant}><h2>{title}</h2>{children}</section>;
}

// State: inferred, or explicit for unions/null
const [count, setCount] = useState(0);                    // number
const [user, setUser] = useState<User | null>(null);

// Events
function Search() {
  const [q, setQ] = useState('');
  const onChange = (e: React.ChangeEvent<HTMLInputElement>) => setQ(e.target.value);
  const onSubmit = (e: React.FormEvent<HTMLFormElement>) => { e.preventDefault(); };
  return <form onSubmit={onSubmit}><input value={q} onChange={onChange} /></form>;
}

// Refs
const inputRef = useRef<HTMLInputElement>(null);          // DOM ref
inputRef.current?.focus();

// Extend native element props
type ButtonProps = ComponentProps<'button'> & { loading?: boolean };
function Button({ loading, children, ...rest }: ButtonProps) {
  return <button disabled={loading || rest.disabled} {...rest}>{children}</button>;
}
```

**Tip:** Prefer a plain function with typed props over `React.FC`. It used to add implicit `children`, and a plain function makes generics easier.

---

### 23.2 Generic Components & Discriminated Props

**Interview priority:** ⭐⭐

```tsx
// Generic list: T inferred from items
interface ListProps<T> {
  items: T[];
  getKey: (item: T) => string | number;
  renderItem: (item: T) => ReactNode;
}
function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return <ul>{items.map(i => <li key={getKey(i)}>{renderItem(i)}</li>)}</ul>;
}
<List items={users} getKey={u => u.id} renderItem={u => u.name} />;   // T = User

// Discriminated props: either a link or a button, never both
type ActionProps =
  | { as: 'link'; href: string; onClick?: never }
  | { as: 'button'; onClick: () => void; href?: never };
function Action(props: ActionProps & { label: string }) {
  return props.as === 'link'
    ? <a href={props.href}>{props.label}</a>
    : <button onClick={props.onClick}>{props.label}</button>;
}

// Typed context without a null default everywhere
function createSafeContext<T>() {
  const Ctx = React.createContext<T | undefined>(undefined);
  const useSafe = () => {
    const v = React.useContext(Ctx);
    if (v === undefined) throw new Error('Missing provider');
    return v;
  };
  return [Ctx.Provider, useSafe] as const;
}
```

---

### 23.3 Interview Questions

**Q1. How do you type `children`?** ⭐
`children: ReactNode`, which accepts elements, strings, numbers, fragments, arrays, `null` and so on. Use `ReactElement` only when you need exactly one element.

**Q2. How do you type an input's `onChange` handler?** ⭐
`(e: React.ChangeEvent<HTMLInputElement>) => void`. Hovering over the inline `onChange` prop in the editor shows the exact type to copy.

**Q3. How do you accept all native button props plus your own?**
`type Props = ComponentProps<'button'> & { loading?: boolean }` (or `ComponentPropsWithoutRef<'button'>`), then spread the rest onto the `<button>`.

**Q4. Should you use `React.FC`?**
It's not required. A plain function with typed props is simpler and supports generics more naturally. Since React 18 types, `FC` no longer adds implicit `children`, so the main historical complaint is gone, but plain functions remain the common style.

**Q5. How do you write a generic component?**
Declare a type parameter on the function (`function List<T>(props: ListProps<T>)`), and TS infers `T` from the props passed in. In `.tsx` arrow functions, write `<T,>` so it isn't parsed as JSX.

**Q6. How do you type props where either `href` or `onClick` is required but not both?**
A discriminated union of prop types, using `?: never` on the property that must not appear in each branch.

---

## 24. Type Challenges (Implement-It Questions)

**Interview priority:** ⭐⭐⭐

Interviewers ask you to rebuild built-in utility types or write small type-level helpers. They check that you can combine mapped types, conditional types, `infer` and recursion.

### 24.1 Rebuild the Built-in Utility Types

**Interview priority:** ⭐⭐⭐

```ts
type MyPartial<T>      = { [K in keyof T]?: T[K] };
type MyRequired<T>     = { [K in keyof T]-?: T[K] };
type MyReadonly<T>     = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyRecord<K extends keyof any, V> = { [P in K]: V };
type MyExclude<T, U>   = T extends U ? never : T;
type MyExtract<T, U>   = T extends U ? T : never;
type MyOmit<T, K extends keyof any> = MyPick<T, MyExclude<keyof T, K>>;
type MyNonNullable<T>  = T extends null | undefined ? never : T;   // built-in is T & {}
type MyReturnType<T extends (...args: any) => any> = T extends (...args: any) => infer R ? R : any;
type MyParameters<T extends (...args: any) => any> = T extends (...args: infer P) => any ? P : never;
type MyAwaited<T> = T extends PromiseLike<infer V> ? MyAwaited<V> : T;
```

---

### 24.2 Deep & Recursive Types

**Interview priority:** ⭐⭐

```ts
type DeepPartial<T> = T extends (...args: any[]) => any
  ? T
  : T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

type DeepReadonly<T> = T extends (...args: any[]) => any
  ? T
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

// JSON value type
type Json = string | number | boolean | null | Json[] | { [key: string]: Json };

// Dot-notation paths of an object: 'user' | 'user.address' | 'user.address.city'
type Paths<T> = T extends object
  ? { [K in keyof T & string]: K | `${K}.${Paths<T[K]>}` }[keyof T & string]
  : never;

interface Config { db: { host: string; port: number }; debug: boolean }
type ConfigPath = Paths<Config>;   // 'db' | 'db.host' | 'db.port' | 'debug'

// Value at a path (pairs with lodash-style get)
type PathValue<T, P extends string> =
  P extends `${infer K}.${infer Rest}`
    ? K extends keyof T ? PathValue<T[K], Rest> : never
    : P extends keyof T ? T[P] : never;

type Port = PathValue<Config, 'db.port'>;   // number
```

---

### 24.3 Tuple & Union Challenges

**Interview priority:** ⭐⭐

```ts
type Length<T extends readonly unknown[]> = T['length'];
type First<T extends unknown[]> = T extends [infer F, ...unknown[]] ? F : never;
type Last<T extends unknown[]>  = T extends [...unknown[], infer L] ? L : never;
type Push<T extends unknown[], V> = [...T, V];
type Concat<A extends unknown[], B extends unknown[]> = [...A, ...B];
type Reverse<T extends unknown[]> = T extends [infer H, ...infer R] ? [...Reverse<R>, H] : [];

type TupleToUnion<T extends readonly unknown[]> = T[number];
type TupleToObject<T extends readonly (string | number)[]> = { [K in T[number]]: K };

type Includes<T extends readonly unknown[], U> =
  T extends [infer H, ...infer R]
    ? (<G>() => G extends H ? 1 : 2) extends (<G>() => G extends U ? 1 : 2) ? true : Includes<R, U>
    : false;   // uses the "exact equality" trick

type IsNever<T> = [T] extends [never] ? true : false;
type IsUnion<T, C = T> = [T] extends [never] ? false
  : T extends C ? ([C] extends [T] ? false : true) : never;

// Union → intersection (classic hard one: relies on contravariant parameter inference)
type UnionToIntersection<U> =
  (U extends any ? (arg: U) => void : never) extends (arg: infer I) => void ? I : never;
type UI = UnionToIntersection<{ a: 1 } | { b: 2 }>;   // { a: 1 } & { b: 2 }
```

---

### 24.4 Practical Typed Functions

**Interview priority:** ⭐⭐⭐

```ts
// Typed event emitter: event name decides the payload type
type Events = { login: { userId: string }; logout: undefined; error: Error };

class TypedEmitter<E extends Record<string, unknown>> {
  private listeners: { [K in keyof E]?: Array<(payload: E[K]) => void> } = {};
  on<K extends keyof E>(event: K, fn: (payload: E[K]) => void) {
    (this.listeners[event] ??= []).push(fn);
    return () => { this.listeners[event] = this.listeners[event]?.filter(f => f !== fn); };
  }
  emit<K extends keyof E>(event: K, payload: E[K]) {
    this.listeners[event]?.forEach(fn => fn(payload));
  }
}
const bus = new TypedEmitter<Events>();
bus.on('login', p => p.userId);        // p: { userId: string }
bus.emit('error', 'oops');             // ❌ string isn't Error

// Typed debounce that keeps the original parameters
function debounce<A extends unknown[]>(fn: (...args: A) => void, ms: number) {
  let t: ReturnType<typeof setTimeout> | undefined;
  return (...args: A) => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), ms);
  };
}

// Typed groupBy
function groupBy<T, K extends PropertyKey>(items: T[], getKey: (item: T) => K): Partial<Record<K, T[]>> {
  const out: Partial<Record<K, T[]>> = {};
  for (const item of items) (out[getKey(item)] ??= []).push(item);
  return out;
}
```

---

### 24.5 Interview Questions

**Q1. Implement `Pick` and `Omit`.** ⭐
`type MyPick<T, K extends keyof T> = { [P in K]: T[P] }`. `Omit` picks the remaining keys: `type MyOmit<T, K extends keyof any> = MyPick<T, Exclude<keyof T, K>>`.

**Q2. Implement `DeepPartial`.** ⭐
A recursive mapped type: for object types, map each key to optional `DeepPartial<T[K]>`; leave primitives and functions as they are. Without the function check, methods would be mapped as objects.

**Q3. Implement `ReturnType` using `infer`.** ⭐
`type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never`.

**Q4. Get the type of the first element of a tuple.**
`type First<T extends unknown[]> = T extends [infer F, ...unknown[]] ? F : never`. `T[0]` also works but gives `undefined` for empty tuples instead of `never`.

**Q5. How would you type dot-notation paths of a nested object?**
A recursive mapped type over string keys producing `` K | `${K}.${Paths<T[K]>}` ``, then index with `[keyof T & string]` to turn the mapped object into a union. Add a depth limit for very deep or recursive types.

**Q6. How do you make an event emitter where each event has its own payload type?**
Parameterise the class with an event map (`Record<string, unknown>`), and make `on`/`emit` generic over `K extends keyof E` with payload type `E[K]`.

**Q7. Implement `TupleToUnion`.**
`type TupleToUnion<T extends readonly unknown[]> = T[number]`. Indexing a tuple with `number` gives the union of its element types.

---

## Revision Cheat Sheet

| § | Topic | One-line takeaway |
|---|---|---|
| [1](#1-what-typescript-is--how-it-works) | How TS works | Compile-time only, erased at runtime; structural typing; `tsc --noEmit` checks |
| [2](#2-basic-types) | Basic types | Lowercase primitives; tuples for fixed positions; `strictNullChecks` on |
| [3](#3-any-unknown-never--void) | any/unknown/never | `unknown` over `any`; `never` = impossible, used for exhaustiveness |
| [4](#4-type-inference-literal-types--widening) | Inference | Annotate params & public returns; `as const` stops widening |
| [5](#5-object-types-interfaces-vs-type-aliases) | Interface vs type | Interfaces merge & extend; types do unions, tuples, computed types |
| [6](#6-union--intersection-types) | Unions | Union = either (narrow first); intersection `&` = both (conflicts → `never`) |
| [7](#7-type-narrowing--type-guards) | Narrowing | `typeof`/`in`/`instanceof`/`is` guards; discriminated unions; `assertNever` |
| [8](#8-functions-in-typescript) | Functions | Type params, not inference; overloads only when unions can't express it |
| [9](#9-generics) | Generics | Keep the input–output link; `K extends keyof T` → `T[K]` |
| [10](#10-type-operators-keyof-typeof--indexed-access) | Type operators | `keyof` keys, `typeof` value → type, `T[K]` lookup, `T[number]` elements |
| [11](#11-utility-types) | Utility types | `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Awaited<ReturnType<…>>` |
| [12](#12-mapped-types) | Mapped types | `{ [K in keyof T]: … }` with `?`/`readonly` modifiers and `as` remapping |
| [13](#13-conditional-types--infer) | Conditional types | `T extends U ? X : Y`; distributes over unions; `infer` extracts parts |
| [14](#14-template-literal-types) | Template literals | String types from unions; `Capitalize`; parse with `infer` |
| [15](#15-classes-in-typescript) | Classes | `private` is compile-time, `#` is runtime; abstract vs interface |
| [16](#16-enums-vs-union-types-vs-const-objects) | Enums | Enums emit code; prefer literal unions or `as const` objects |
| [17](#17-type-assertions-non-null-satisfies--as-const) | Assertions | `as` and `!` are unchecked; `satisfies` checks without widening |
| [18](#18-type-compatibility-structural-typing--variance) | Compatibility | More props is fine; excess-property check on fresh literals; params contravariant |
| [19](#19-modules-declaration-files--augmentation) | Modules & .d.ts | `import type`; `@types`; `declare module`; augmentation via merging |
| [20](#20-tsconfig--strict-mode) | tsconfig | `strict` + `noUncheckedIndexedAccess`; `bundler` resolution for apps |
| [21](#21-decorators) | Decorators | Standard (TS 5) vs legacy (Angular/Nest); run at runtime |
| [22](#22-real-world-patterns) | Real world | Validate boundaries with Zod; brands for IDs; Result unions |
| [23](#23-typescript-with-react) | TS + React | `ReactNode` children; `ChangeEvent<HTMLInputElement>`; generic components |
| [24](#24-type-challenges-implement-it-questions) | Type challenges | Mapped + conditional + `infer` + recursion rebuild every utility type |

---

## Commonly Confused Pairs

| Pair | The difference in one line |
|---|---|
| `any` vs `unknown` | Disables checking vs must narrow before use |
| `never` vs `void` | Can't happen vs result not meant to be used |
| `interface` vs `type` | Mergeable object shapes vs any type expression |
| Union vs intersection | One of vs all of |
| `extends` (interface) vs `&` | Errors on conflicts vs conflicts become `never` |
| `extends` in generics vs conditionals | Constraint on a parameter vs "is assignable to" test |
| `as` vs `satisfies` | Forces a type vs checks while keeping the inferred type |
| Annotation vs `satisfies` | Widens to the declared type vs keeps literal detail |
| `as const` vs `Object.freeze` | Compile-time literal + readonly vs runtime (shallow) freeze |
| `private` vs `#private` | Compile-time only vs enforced by the JS engine |
| Abstract class vs interface | Has implementation, exists at runtime vs shape only, erased |
| `enum` vs literal union | Emits a runtime object, nominal-ish vs pure type, accepts raw strings |
| `Exclude` vs `Omit` | Removes union members vs removes object properties |
| `Pick` vs `Extract` | Keeps object properties vs keeps union members |
| `x?: T` vs `x: T` or `undefined` | May be missing vs must be present (value may be `undefined`) |
| `keyof` vs `typeof` | Keys of a type vs type of a value |
| `.ts` vs `.d.ts` | Code + types vs types only |
| `target` vs `lib` | Output syntax level vs which built-in APIs are typed |
| Type guard (`is`) vs assertion function (`asserts`) | Returns boolean, narrows in branch vs throws, narrows the rest of scope |
| Covariance vs contravariance | Same direction (returns, arrays) vs opposite (parameters) |

---

> **Final tip:** For each topic, practise the **one-paragraph explanation out loud**, then **write the type from memory** (`Pick`, `Omit`, `DeepPartial`, `ReturnType`, a discriminated union with `assertNever`), then explain **where it lives at runtime** (usually: nowhere). Interviewers listen for whether you know where the type system ends and runtime validation must begin.
