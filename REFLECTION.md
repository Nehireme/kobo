# CA3 Reflection

## 1. Short-circuiting

In `src/interpreter.rs:153`, `or` first evaluates the left operand and returns it immediately
when truthy; otherwise it evaluates the right operand at `src/interpreter.rs:156`. In
`src/interpreter.rs:158`, `and` similarly evaluates the right only when the left is truthy,
and otherwise returns the left at `src/interpreter.rs:160`. Therefore `nil or "fallback"` is
`"fallback"`, while `0 and 1` is `1`, because `0` is truthy under section 2.1 and is not
replaced by a boolean. Returning `true` or `false` would lose operand values and would make
these expressions print and feed later expressions incorrectly.

## 2. Resolution and scope cleanup

`lookup` in `src/resolver.rs:132` searches resolved locals from innermost to outermost and
returns a local `depth` and `slot`; if no local matches it, it deliberately returns a global
at `src/resolver.rs:145`. `end_scope` in `src/compiler.rs:298` emits one `Pop` for each local
counted by resolution. Resolving once replaces runtime name searches with direct stack slots,
so the VM avoids hash-map lookup on every variable read and write. If `end_scope` emitted too
few pops, stale locals remain on the VM stack and shift later slots, most visibly in
`tests/phase-4/valid/locals_slots.kobo`; this is caught by the phase-4 VM suite. The
phase-3 tree walk removes a whole scope with `Environment::pop_scope`, so it would not catch
the VM-only stack leak.

## 3. Const extension

The extension is `const` declarations. `src/token.rs:32` adds the token kind and
`src/token.rs:99` recognises `const`; `src/parser.rs:96` requires a name, `=`, an initialiser,
and `;`. `src/ast.rs:110` carries const declarations and `src/printer.rs:26` prints them.
`src/resolver.rs:171` resolves their initialisers and declarations, while
`src/resolver.rs:132` marks const names as const locals or globals. The tree walk rejects
assignment at `src/interpreter.rs:121`. The bytecode path stores const globals in
`src/chunk.rs:27` and emits the matching assignments at `src/compiler.rs:193` and
`src/compiler.rs:200`; `src/vm.rs:79` and `src/vm.rs:123` reject them at runtime.

The bytecode path was harder because it needed explicit const opcodes and runtime metadata:
global const names have to be tracked in `const_globals`, and local const assignments need
separate `SetConstLocal` instructions. The tree walk can decide from the resolved AST directly.
The important extension history is commit `a1a3be3`, whose line
`todo!("evaluate")` in `src/interpreter.rs` left all evaluation unfinished, and the fixed
commit for this implementation replaces it with the real operand, short-circuit, and assignment
logic; its hash is recorded at submission by this repository's new CA3 commit.
