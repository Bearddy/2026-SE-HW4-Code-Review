# Code Review Defect List — FibonacciHeap.cpp

## Basic Information

| Item | Content |
|---|---|
| Inspection ID | FIB-CR-2026-001 |
| Work Product | FibonacciHeap.cpp |
| Reviewers | 謝絜淩 112062220、崔睿仁 112062261 |
| Checklist / Classification Reference | Classification-of-Fault-Types.pdf、NASA SOFTWARE FORMAL INSPECTIONS GUIDEBOOK.pdf |

## Severity Definition

| Severity | Definition |
|---|---|
| Critical | Defect prevents compilation or makes the program impossible to execute. |
| Severe | Defect may cause incorrect heap behavior, runtime crash, infinite loop, or invalid memory access. |
| Moderate | Defect causes wrong result in some cases or violates important implementation assumptions. |
| Minor | Defect mainly affects maintainability, readability, coding style, or non-critical output. |

## Reviewer Preparation Records

### R1 — 謝絜淩 112062220

| Num | Location | Severity | Type / ChkRef | Description |
|---:|---|---|---|---|
| 1 | Line 30, 47 | Critical | Interface/timing problem — Subroutine/module mismatch | Class declaration says `node InitializeHeap();`, but implementation returns `node *`. Constructor also assigns the result to `H`, a `node *`. The return type is inconsistent and causes a compile-time type mismatch. |
| 2 | Line 49 | Critical | Logic problem — Forgotten cases or steps | Missing semicolon after `np = NULL`, causing compilation failure. |
| 3 | Line 82 | Critical | Documentation / source quality problem — Inconsistencies | Extra closing brace after `Insert()`. This breaks class method definition structure and causes compilation failure. |
| 4 | Lines 84–104 | Severe | Interface/timing problem — Inconsistent subroutine arguments | `Fibonnaci_link()` is declared to return `int`, but no value is returned. This is inconsistent with its signature and may lead to undefined behavior. |
| 5 | Lines 107–116 | Severe | Extreme conditions neglected | `Union()` directly dereferences `H->left` and `H2->left` without checking whether `H1` or `H2` is `NULL`. Union with an empty heap can crash. |
| 6 | Lines 120–136 | Moderate | Interface/timing problem — Subroutine/module mismatch | `Display()` returns `int`, but the normal non-empty path reaches the end without returning a value. |
| 7 | Lines 140–144, 184 | Critical | Data-handling problem — Variable-type incorrect | `p` is declared as `node`, but `z` is `node *`; `p = z`, `ptr = p`, and `return p` are invalid pointer/object conversions. |
| 8 | Lines 158–169 | Critical | Logic problem — Missing condition test | The `do { ... } while` block is malformed. The parent update and loop progression are outside the intended braces, causing syntax/logic errors. |
| 9 | Line 176 | Moderate | Computational problem — Operator in equation incorrect | Uses bitwise `&` instead of logical `&&` in a condition. It may evaluate both operands unnecessarily and is semantically incorrect for Boolean logic. |
| 10 | Lines 194–195 | Severe | Logic problem — Iterating loop incorrectly | `for (i = 0; i <= D; i--)` decrements `i` from zero, causing out-of-bounds access and possible infinite loop. |

### R2 — 崔睿仁 112062261

| Num | Location | Severity | Type / ChkRef | Description |
|---:|---|---|---|---|
| 1 | Lines 207–209 | Critical | Logic problem — Missing condition test | `while (A[d] != NULL)` is followed by a stray closing brace before the intended loop body, breaking the control structure. |
| 2 | Lines 236–237 | Critical | Logic problem — Forgotten cases or steps | `while (x != H1)` lacks a terminating semicolon or proper loop body. `H = NULL` is not clearly scoped and causes syntax/control-flow problems. |
| 3 | Lines 238–256 | Severe | Data-handling problem — Accessed or stored data incorrectly | Rebuilding the root list in `Consolidate()` uses `A[j]->right = H->right` instead of linking consistently with the circular doubly linked list. This may corrupt the heap root list. |
| 4 | Line 261 | Critical | Interface/timing problem — Inconsistent subroutine arguments | `Decrease_key(node H1, x, int k)` has invalid parameter declaration and does not match class prototype `Decrease_key(node *, int, int)`. |
| 5 | Lines 263, 267, 280–281 | Critical | Interface/timing problem — Inconsistent subroutine arguments | `H1` is used as a pointer, but line 261 declares it incorrectly. Calls to `Find`, `Cut`, and `Cascase_cut` rely on pointer semantics. |
| 6 | Lines 261–288 | Severe | Interface/timing problem — Subroutine/module mismatch | `Decrease_key()` is declared to return `int`, but the successful path reaches the end without returning a status value. |
| 7 | Lines 312–326 | Critical | Logic problem — Forgotten cases or steps | `Cascase_cut()` lacks a closing brace before `Find()` begins, so the following function definition is nested/broken. |
| 8 | Line 334 | Critical | Logic problem — Forgotten cases or steps | Missing semicolon after `return p`, causing compilation failure. |
| 9 | Lines 327–345 | Severe | Logic problem — Extreme conditions neglected | `Find()` dereferences `x` immediately after `node *x = H` without checking whether `H` is `NULL`. Searching an empty subtree can crash. |
| 10 | Line 358 | Critical | Interface/timing problem — Wrong subroutine called / expression malformed | Uses `cout << "Key not Deleted" < endl;`; should use `<< endl`. The current expression is invalid and causes compilation failure. |

## Consolidated Defect List

| Num | Location | Severity | Type / ChkRef | Description |
|---:|---|---|---|---|
| 1 | Line 30, 47 | Critical | Interface/timing problem — Subroutine/module mismatch | `InitializeHeap()` declaration and implementation have inconsistent return types (`node` vs. `node *`). |
| 2 | Line 49 | Critical | Logic problem — Forgotten cases or steps | Missing semicolon after `np = NULL`. |
| 3 | Line 82 | Critical | Documentation / source quality problem — Inconsistencies | Extra closing brace after `Insert()`, breaking function/class structure. |
| 4 | Lines 84–104 | Severe | Interface/timing problem — Inconsistent subroutine arguments | `Fibonnaci_link()` returns `int` but does not return a value. |
| 5 | Lines 107–116 | Severe | Extreme conditions neglected | `Union()` does not handle empty heap inputs before dereferencing heap pointers. |
| 6 | Lines 120–136 | Moderate | Interface/timing problem — Subroutine/module mismatch | `Display()` returns `int`, but the non-empty path has no return statement. |
| 7 | Lines 140–144, 184 | Critical | Data-handling problem — Variable-type incorrect | `Extract_Min()` mixes `node` object and `node *` pointer incorrectly. |
| 8 | Lines 158–169 | Critical | Logic problem — Missing condition test | Malformed `do-while` block in child promotion logic. |
| 9 | Line 176 | Moderate | Computational problem — Operator in equation incorrect | Uses bitwise `&` instead of logical `&&`. |
| 10 | Lines 194–195 | Severe | Logic problem — Iterating loop incorrectly | Array initialization loop decrements `i`, causing invalid access/infinite loop risk. |
| 11 | Lines 207–209 | Critical | Logic problem — Missing condition test | Malformed `while (A[d] != NULL)` block in consolidation logic. |
| 12 | Lines 236–237 | Critical | Logic problem — Forgotten cases or steps | Malformed `while (x != H1)` statement and unclear assignment scope. |
| 13 | Lines 238–256 | Severe | Data-handling problem — Accessed or stored data incorrectly | Root list reconstruction may corrupt circular doubly linked list links. |
| 14 | Line 261 | Critical | Interface/timing problem — Inconsistent subroutine arguments | `Decrease_key()` implementation has invalid parameter list and does not match prototype. |
| 15 | Lines 263, 267, 280–281 | Critical | Interface/timing problem — Inconsistent subroutine arguments | `H1` is used as a pointer despite invalid declaration. |
| 16 | Lines 261–288 | Severe | Interface/timing problem — Subroutine/module mismatch | `Decrease_key()` returns `int` but success path has no return value. |
| 17 | Lines 312–326 | Critical | Logic problem — Forgotten cases or steps | Missing closing brace for `Cascase_cut()` before `Find()` definition. |
| 18 | Line 334 | Critical | Logic problem — Forgotten cases or steps | Missing semicolon after `return p`. |
| 19 | Lines 327–345 | Severe | Logic problem — Extreme conditions neglected | `Find()` does not check `H == NULL` before dereferencing. |
| 20 | Line 358 | Critical | Interface/timing problem — Expression malformed | Uses `< endl` instead of `<< endl`, causing compilation failure. |

## Defect Summary

| Severity | Count |
|---|---:|
| Critical | 12 |
| Severe | 6 |
| Moderate | 2 |
| Minor | 0 |
| Total | 20 |
