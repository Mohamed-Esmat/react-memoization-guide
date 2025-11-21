# React Memoization Essentials

> A student-friendly, production-quality guide to `React.memo`, `useMemo`, and `useCallback`: what they do, when they help, when they hurt, and how to apply them responsibly.

---
## Table of Contents
1. Motivation & Core Idea
2. Mental Model of Rendering
3. The Three Memoization Tools
   - React.memo
   - useMemo
   - useCallback
4. When (and When *Not*) to Use Each
5. Decision Flowchart & Quick Checklist
6. Code Examples (Fundamentals → Combined Usage → Mini Project)
7. Common Pitfalls & Debugging Patterns
8. Performance Profiling Workflow
9. FAQ (Student Questions)
10. Practical Exercises
11. Reference Summary (Cheat Sheet)
12. Further Reading & Sources

---
## 1. Motivation & Core Idea
React re-runs a component function on **every render triggered by state or prop changes**. Most of the time, this is fast enough. Memoization gives React permission to **reuse prior results** (component output, computed value, or function identity) to *avoid unnecessary work*.

Memoization helps in two ways:
- Reduce work per render (skip heavy calculations / object creation).
- Avoid needless re-renders (prevent pure children from re-rendering due to parent updates unrelated to them).

> Only optimize what you’ve proven is slow. Premature memoization = cognitive overhead without benefit.

---
## 2. Mental Model of Rendering
Imagine each render as: **(Props + State) → Component Function → JSX Output**.
- If inputs change, recompute output.
- Without memoization, every nested child runs again.
- Memoization introduces *selective reuse*:
  - Component-level reuse (`React.memo`).
  - Value-level reuse (`useMemo`).
  - Function identity reuse (`useCallback`).

Shallow equality determines reuse for props; dependency arrays determine reuse for hooks.

---
## 3. The Three Memoization Tools
### 3.1 `React.memo(Component)`
Wraps a function component, creating a **pure** version: same props → skip re-render (shallow compare). It still re-renders on:
- Changed props (reference or primitive value).
- Its own state updates.
- Relevant Context changes.

Optional second argument: custom comparison `(prevProps, nextProps) => boolean`. Use sparingly—deep comparisons can cost more than rendering.

### 3.2 `useMemo(factory, deps)`
Caches the **result of a calculation**. Recomputes only when dependencies change (`Object.is`). Use it for:
- Expensive derived data (filtering, sorting, transforms).
- Stable object/array references passed to memoized children.
- Values used as dependencies elsewhere (avoid unnecessary effect/memo recalculation).

Never rely on it for correctness—code must work *without* it.

### 3.3 `useCallback(callback, deps)`
Caches a **function identity**. Returns the same function instance unless dependencies change. Primary use cases:
- Passing callbacks to memoized children to prevent prop identity churn.
- Stable dependencies in other hooks (`useEffect`, `useMemo`).

It does *not* make the function faster—it just keeps the reference stable.

---
## 4. When (and When *Not*) to Use Each
| Tool | Use When | Avoid When |
|------|----------|------------|
| `React.memo` | Child is pure, re-renders often with identical props, and rendering is moderately expensive | Props always change, or child render is trivial |
| `useMemo` | Heavy calculation or stabilizing object/array for a memoized child | Cheap computation; unclear performance need |
| `useCallback` | Passing callback to memoized child / hook dependencies need stable identity | Local inline handler not passed down / no dependency usage |

> Add after profiling: If you don’t *feel* lag or see highlighted re-renders wasting time in the Profiler, skip it.

---
## 5. Decision Flowchart & Quick Checklist
**Flowchart (verbal):**
1. Is something slow or re-rendering excessively? If no → do nothing.
2. Is the cost due to repeating a heavy calculation? → `useMemo`.
3. Is the cost due to a pure child re-rendering with same props? → `React.memo`.
4. Are changing prop references (inline objects/functions) defeating memoization? → stabilize them with `useMemo` / `useCallback`.
5. Still slow? Profile deeper: Are you over-memoizing? Is reconciliation cheap anyway?

**Pre-Optimization Checklist:**
- [ ] Verified actual performance issue (Profiler / user feedback).
- [ ] Component is pure (no hidden side effects depending on render order).
- [ ] Identified specific expensive calculation or wasted render.
- [ ] Chosen minimal memoization primitive(s).
- [ ] Ensured dependency arrays are complete (no stale closures).
- [ ] Re-profiled after change.

---
## 6. Code Examples
### 6.1 Basic `React.memo`
```jsx
import React, { memo } from 'react';

const Greeting = memo(function Greeting({ name }) {
  console.log('Greeting render');
  return <h1>Hello, {name}!</h1>;
});

export default Greeting;
```
Parent re-renders with same `name` → child skipped.

### 6.2 Avoiding Unrelated Re-Renders
```jsx
import React, { useState, memo } from 'react';

function Counter({ count }) {
  console.log('Counter render');
  return <p>Count: {count}</p>; }

const MemoCounter = memo(Counter);

export default function App() {
  const [count, setCount] = useState(0);
  const [toggle, setToggle] = useState(false);

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <button onClick={() => setToggle(t => !t)}>Toggle</button>
      <MemoCounter count={count} />
      <p>Toggle is {toggle.toString()}</p>
    </div>
  );
}
```
`MemoCounter` skips render on `toggle` changes.

### 6.3 `useMemo` for Derived Data
```jsx
import React, { useState, useMemo } from 'react';

function ExpensiveList({ items }) {
  const [filter, setFilter] = useState('');
  const filteredItems = useMemo(() => {
    console.log('Filtering items...');
    return items.filter(item => item.toLowerCase().includes(filter.toLowerCase()));
  }, [items, filter]);

  return (
    <div>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      <ul>{filteredItems.map(item => <li key={item}>{item}</li>)}</ul>
    </div>
  );
}
```
Heavy filter only reruns when inputs change.

### 6.4 `useCallback` for Stable Handlers
```jsx
import React, { useState, memo, useCallback } from 'react';

const Button = memo(function Button({ onClick }) {
  console.log('Button render');
  return <button onClick={onClick}>Click me</button>; });

export default function App() {
  const [count, setCount] = useState(0);
  const increment = useCallback(() => setCount(c => c + 1), []); // stable

  return (
    <div>
      <p>Count: {count}</p>
      <Button onClick={increment} />
    </div>
  );
}
```

### 6.5 Combining Them
```jsx
const data = useMemo(() => ({ a: x, b: y }), [x, y]);
const onClick = useCallback(() => doSomething(x), [x]);
return <Child data={data} onClick={onClick} />; // Child wrapped in React.memo
```

### 6.6 Mini Project: User Directory
`App.js`
```jsx
import React, { useState, useMemo, useCallback } from 'react';
import UserTable from './UserTable';

const allUsers = [
  'Alice Johnson','Bob Smith','Charlie Brown','Diana Prince','Evan Davis','Fiona Garcia'
];

export default function App() {
  const [search, setSearch] = useState('');
  const [darkMode, setDarkMode] = useState(false);

  const filteredUsers = useMemo(() => {
    console.log('Filtering users');
    const lower = search.toLowerCase();
    return allUsers.filter(name => name.toLowerCase().includes(lower));
  }, [search]);

  const onSearchChange = useCallback(e => setSearch(e.target.value), []);
  const toggleTheme = () => setDarkMode(d => !d);

  const style = {
    fontFamily: 'Arial, sans-serif', padding: '1rem',
    background: darkMode ? '#333' : '#fff', color: darkMode ? '#eee' : '#111'
  };

  return (
    <div style={style}>
      <h2>User Directory</h2>
      <button onClick={toggleTheme}>Toggle {darkMode ? 'Light' : 'Dark'} Mode</button>
      <div>
        <label>Search: <input value={search} onChange={onSearchChange} /></label>
      </div>
      <UserTable users={filteredUsers} />
    </div>
  );
}
```
`UserTable.js`
```jsx
import React, { memo } from 'react';
export default memo(function UserTable({ users }) {
  console.log('UserTable render');
  return (
    <table border="1" cellPadding="8">
      <thead><tr><th>Name</th></tr></thead>
      <tbody>{users.map(name => <tr key={name}><td>{name}</td></tr>)}</tbody>
    </table>
  );
});
```
Behavior: Theme toggles do **not** re-render `UserTable`; search updates do.

---
## 7. Common Pitfalls & Debugging Patterns
| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Inline objects/arrays defeat `React.memo` | Child always re-renders | Wrap in `useMemo` / lift outside component |
| Inline functions to memoized child | Child re-renders each parent render | Use `useCallback` with proper deps |
| Missing dependency in `useMemo` / `useCallback` | Stale value / logic mismatch | Include all referenced reactive values (use ESLint hook rules) |
| Over-memoization | Complex code, negligible gain | Remove memo—measure first |
| Custom deep compare too heavy | Slower overall | Prefer shallow props or restructure data |
| StrictMode double logs (dev) | Confusing "runs twice" | Test production build for real metrics |
| Stale closure (empty deps) | Handler uses old state | Add state/props to deps or refactor |

**Debug Toolkit:**
- `console.log('Render', props)` in suspect child.
- React DevTools Profiler flame chart to spot expensive trees.
- `console.time` around heavy calculations before & after `useMemo`.
- Check dependency arrays—trust the ESLint rule.

---
## 8. Performance Profiling Workflow
1. Reproduce perceived slowdown.
2. Open React DevTools Profiler; record interaction.
3. Identify components with frequent or long renders.
4. Ask: Is the *work* expensive, or just *unnecessary repetition*?
5. Apply minimal memoization tool (value vs component vs callback).
6. Re-profile: Did render count or duration drop meaningfully? (≥ ~10–20% or resolves jank.)
7. Document rationale (future maintainers understand why it exists).

> If time saved < complexity added, revert.

---
## 9. FAQ (Student Questions)
**Q: Does `useCallback` make my function faster?**  
A: No. It only keeps the same reference to help memoized children / dependency comparisons.

**Q: Should I wrap every component in `React.memo`?**  
A: No. Adds overhead. Use when repeated renders with identical props are a proven cost.

**Q: Why didn’t `React.memo` prevent a re-render?**  
A: Props changed by reference (new object/array/function) or component state/context changed.

**Q: Can I skip the dependency array?**  
A: No—incorrect logic or stale closures. Add dependencies or refactor.

**Q: Is memoization required for correctness?**  
A: Never. It’s strictly a performance hint.

**Q: Why is my memoized value recalculating anyway?**  
A: Dependencies changed, or in dev StrictMode you see double invocation. Production build behaves normally.

---
## 10. Practical Exercises
1. Wrap a simple child in `React.memo`; add a parent state unrelated to its props; verify skipped renders.
2. Implement an expensive list filter without `useMemo`; measure time; add `useMemo`; compare.
3. Pass inline callback to memoized child; then convert to `useCallback` and observe render count.
4. Intentionally omit a dependency; observe stale behavior; fix it.
5. Replace a custom deep compare with restructuring props (flatten primitives) and measure impact.

---
## 11. Reference Summary (Cheat Sheet)
```text
React.memo: component-level skip; shallow prop compare.
useMemo(fn, deps): caches computed value; include all deps.
useCallback(fn, deps): caches function identity; helps memoized children & hook deps.
Shallow compare fails if new object/array/function each render.
Profile first. Remove if cost > benefit.
```
**Golden Rule:** Optimize *after* correctness + profiling.

---
## 12. Further Reading & Sources
Authoritative & expert resources used to shape this guide:
- React Docs: `memo`, `useMemo`, `useCallback` – https://react.dev/reference/react
- Josh W. Comeau: Understanding `useMemo` and `useCallback` – https://www.joshwcomeau.com/react/usememo-and-usecallback/
- React.memo Demystified (cekrem) – https://cekrem.github.io/posts/react-memo-when-it-helps-when-it-hurts/

(Repeated raw citation entries from the original draft were consolidated for clarity.)

---
## Attribution & Usage
You may distribute this README to students for educational purposes. Content distilled from official documentation and public expert articles; ensure learners also explore original sources for deeper context.

---
## Final Reminder
React is fast by default. Memoization is a *scalpel*, not a *hammer*. Use it precisely, measure outcomes, and favor readability over speculative micro-optimizations.

Happy rendering! 🎯
