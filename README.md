# pythra-mantiq

A **vertical-slice transpile** of the [PyThra](https://github.com/user/pythra-toolkit)
declarative GUI toolkit (Python, ~50k LOC) into **Mantiq**, the systems language from
the nizam-lang project. This is not an automatic transpilation — it is a hand-port of
the core UI model, demonstrating that Mantiq can host a real reconciler-based UI
framework as a stepping stone toward a JIT/hot-reload UI story.

## What is ported

| PyThra (Python) | pythra-mantiq (Mantiq) | Notes |
|---|---|---|
| `base.py` (Widget, Key) | `src/widget.nz` | Widget struct, uid/key model, HTML stub + escaping |
| `widgets.py` (starter set) | `src/widgets.nz` | Text, Container, Column, Row, ElevatedButton, … |
| `state.py` (State) | `src/state.nz` | State base with framework back-pointer |
| `reconciler.py` (1162 LOC) | `src/reconciler.nz` | INSERT / UPDATE / REMOVE / MOVE diffing, html-id registry |
| HTML document serializer | `src/render.nz` | rendered-map → HTML document |
| Framework / mount / setState | `src/framework.nz` | render loop, state attachment |
| counter demo app | `src/counter.nz`, `src/demo.nz` | counter + keyed list; exercises all patch kinds |

### Architecture decisions forced by Mantiq (current compiler)

- **No fn-typed struct fields** (they mis-type on assignment), so widget build hooks
  are `build_kind` integer tags dispatched by the framework instead of function
  pointers.
- **Internal ids derive from allocation addresses** (the leak-mode allocator never
  reuses memory), avoiding module-level mutable pointer globals.
- No import cycles between modules (the frontend hangs); `generate_html_stub` lives
  in `widget.nz` for that reason.
- String literals passed to `String`-typed free-fn params arrive as raw `cstr`, so
  hot params like `patch_new(action as cstr, …)` take `cstr` explicitly.

## mtq/ — Mantiq (.mq) mode OO slice

A second slice of the port: the PyThra object model expressed in **Mantiq
(.mq) mode** — Python-style classes, `__init__`/`__repr__` dunders,
inheritance with `super().__init__(...)`, f-strings, kwargs ctors.

| File | Contents |
|---|---|
| `mtq/test_cc.mq` | Minimal OO smoke test (class + declared field + `__init__`) |
| `mtq/widget.mq` | `Key`, `Framework`, `Widget` core (base.py port) |
| `mtq/widgets.mq` | `Container(Widget)` — first subclass, super chain |
| `mtq/demo.mq` | Builds a small tree; exercises ctors, super, methods, Dict |

**Toolchain note**: `__init__` auto-invocation + inherited field indices
(#15/#16) shipped in **nizam v0.3.3**; inherited METHOD calls (#17) need
nizam master with the `__base_` call-site fallback (next release). Build
a compiler from master (chain tooling or `nizam build src/main.nz`), then:

```sh
LD_LIBRARY_PATH=<mantiq-repo> nizam build mtq/demo.mq -o /tmp/pythra-mtq-demo \
    --lib-dir <mantiq-repo>
/tmp/pythra-mtq-demo
```

### Verified working
- Classes with declared fields; `__init__` auto-invocation (exact-arity ctors)
- `super().__init__(kwargs)` chains; inherited FIELD access (flattened layout)
- Inherited METHOD calls on instances (`__base_` static fallback, #17)
- `__repr__`/dunder methods; f-strings; `print`
- `Set[str]()` / `Dict[String, String]()` ctors; dict index assignment/read
- Module-level functions + globals (`set_framework` pattern)

### Known gaps (mantiq issues)
- `Dict[str, Any]` **fully fixed on mantiq master (#18 + #19 + #22)** —
  str-alias keys/values size correctly; `Any`-valued literal items AND
  index-assign/var/field writes box into fat `{ ptr, ptr }` slots (data
  box + RTTI); and reads unbox back via `expr to T`
  (`r["css"] to String`, `x to i32`). The mtq slice can switch off the
  `Dict[String, String]` workaround for both writes and typed reads.
  Remaining: implicit (cast-free) assignment unbox, and Any equality /
  printf integration (rides on #20).
- `@classmethod` / class-level state (#10, #14) — module globals instead
- `isinstance` / `hash` builtins (#12) — strcmp / placeholder workarounds in Key
- Bare `Tuple` / `()` literals (#9)
- Empty strings clone to a null data ptr — `printf("%s")` renders `(null)`

Parity notes live inline in the sources.

## Reconciliation semantics (verified by `src/demo.nz`)

```
initial render   → 7× INSERT            (whole tree)
increment count  → 1× UPDATE            (only the changed counter Text)
append item      → 1× INSERT            (delta only)
remove item      → 1× REMOVE            (keyed by content → stable siblings)
swap items       → 1× MOVE              (alpha moves before gamma)
```

The DOM is stable across rebuilds: each widget carries a `Key` (or derives a unique
id from its allocation address), so rebuilt widgets with matching keys keep their
`html_id` and only real differences become patches.

## Build & run

Works with the **installed Nizam release v0.3.1+** (no dev toolchain needed):

```sh
nizam run src/demo.nz        # prints patches + HTML, writes /tmp/pythra-demo.html
```

The demo also writes `/tmp/pythra-demo.html` — open it in a browser to see the
rendered counter (button `onclick` wiring is emitted but inert without the
JS bridge, which is out of scope for the slice).

### Troubleshooting (nizam ≤ 0.3.0 — all fixed in v0.3.1)

- **`duplicate struct declaration` in `std/collections.nz`**: a stale user-local
  std in `~/.local/lib/mantiq/std` shadows the packaged std. v0.3.1 resolves
  stdlib roots in priority order with a `std/VERSION` gate so stale installs
  can't shadow packaged ones. For 0.3.0:
  ```sh
  mv ~/.local/lib/mantiq/std ~/.local/lib/mantiq/std.bak
  ln -s /usr/lib/mantiq/std ~/.local/lib/mantiq/std
  ```
- **segfault while compiling**: the frontend overflowed the default 8 MB stack.
  v0.3.1 raises its own stack limit at startup. For 0.3.0: `ulimit -s unlimited`.

The demo also writes `/tmp/pythra-demo.html` — open it in a browser to see the
rendered counter (button `onclick` wiring is emitted but inert without the
JS bridge, which is out of scope for the slice).

## Status

- [x] Widget/Key/uid model, props dicts, children lists
- [x] Reconciler: INSERT / UPDATE / REMOVE / MOVE with key matching + dedupe
- [x] HTML stub generation with style/escape handling
- [x] Document serializer from the rendered map
- [x] Counter demo exercising all patch kinds
- [ ] JS event bridge (onclick → setState round-trip)
- [ ] Styles (PyThra `styles.py` → inline CSS subset)
- [ ] Stateful subtrees with per-branch state (single global State for now)
