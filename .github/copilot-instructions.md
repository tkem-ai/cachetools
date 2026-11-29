# Copilot Instructions for cachetools

**cachetools** provides memoizing collections and decorators. Pure Python ≥ 3.10, no
runtime dependencies, inline type stubs (`py.typed`). Single maintainer; `master` is the
release branch, and this branch maintains the 7.3 series.

## Ground Rules

- **Run everything through `tox`** (`tox -e <env> -- <posargs>`), never bare `pytest`,
  `ruff` or `pyright`. CI runs CPython 3.10–3.15, free-threaded 3.13t–3.15t and PyPy.
- **Do not edit `CHANGELOG.rst` or bump `__version__`** unless the maintainer asks.
- **Pickling caches is unsupported.** It happens to work (`test_pickle*`), but the
  format may change in any release. Do not document, advertise or build on it.
- PRs reference an open issue (except trivial fixes), in separate commits:
  `Fix #123: ...`, `Tests for #123: ...`, `Docs for #123: ...`.
- New behavior needs tests under `tests/`; user-visible features need docs in
  `docs/index.rst` (doctested). Keep `README.rst` examples in sync with it.
- Docs style: wrap at column 70, two spaces after a sentence, no semicolons, single
  backticks for parameters and roles. `CHANGELOG.rst` entries are imperative one-liners
  with ``double backticks`` and no issue numbers, tagged "(breaking change)",
  "(potentially breaking change)" or "(broken since vX.Y.Z)"; every `Fix #123` commit
  gets one, and docs-only, test-only and speed-up work one "Minor/Various ...
  improvements." line each.
- Prefer clarity and performance over DRY: the decorator modules duplicate one wrapper
  per lock/condition/info combination. Apply changes to **all** variants.
- Scratch files go in `.cache/tmp/` inside the workspace, never `/tmp`; remove it when
  done.

## Architecture

**Caches** (`__init__.py`): a value's size must not change after insertion. With the
default `getsizeof` the size dict is `None` and `getsizeof()` is never called.
Subclasses override `__setitem__`, `__delitem__`, `popitem()`, `clear()` and optionally
`__getitem__`; after the parent `__getitem__`, check the subclass's own bookkeeping (not
`key in self`), since `__missing__` may not store the item. `popitem()` evicts via
`del self[key]`, so `__delitem__` overrides see evictions. `items()` and `values()` read
through `__getitem__` and count as a use of every item; inspect state with
`list(cache)`. `LFUCache` keeps an `OrderedDict` of keys per use count, so ties discard
the least recently used key in O(1) (#461). Timed caches (`TTLCache`, `TLRUCache`)
freeze time per operation through a re-entrant `_Timer` and expire lazily: `__len__`,
`__repr__` and `currsize` call `expire()`, `clear()` does not, and every insert and
`popitem()` must keep calling this documented hook. Look links and items up with
`.get()`, not by catching `KeyError`. `LFUCache` and `TTLCache` links pickle without
`next`/`prev` (#474) and `__setstate__` relinks them. `__copy__` shares `__dict__`, then
each class replaces its own state (#473).

**`@cached`** (`_cached.py`): one closure per lock/condition/info combination;
`condition` without `lock` serves as both. Call `functools.update_wrapper()` *before*
setting wrapper attributes so stacked decorators keep their state. `info=False` sets
`cache_info = None`; `cache=None` is deprecated.

**`@cachedmethod`** (`_cachedmethod.py`, `_descriptor.py`): each variant defines a
`Descriptor` with a per-instance `Wrapper(obj, descriptor)` stored in `obj.__dict__`;
`super()` lookups use `obj.__dict__["__cachetools_cachedmethods"]`. A missing or
read-only `__dict__` raises `TypeError` from `info=True` descriptors; `info=False` ones
(`_ClassMethodDescriptor`) warn and run a throwaway `Wrapper`, as does their
**deprecated** `@classmethod` use. Class access returns a lazy `_Unbound` object, not a
function, so `create_autospec()` strips the receiver (#443). Pickle and deepcopy (#417)
rebuild wrappers through their descriptor, so counters reset;
`_MethodDescriptor._lookup` must stay importable. Pending sets are per instance; they
and every receiver (`self, /`, also in the method keys) are positional-only, so methods
may take `pending` or `self` keyword arguments (#451).

**Shared**: wrappers swallow `ValueError` on store; locked variants release the lock
while computing and store via `setdefault()`; the condition tier waits
`while k in pending` and calls `notify_all()`, so same-key recursion deadlocks there. A
separate `condition` must be built on the `lock`. The `func.py` decorators pass a lock,
`condition=Condition(lock)` and `info=True`, since `with cond:` runs Python-level
methods (#485). `hashkey` returns a `_HashedTuple` using the C tuple hash.

**Type stubs** (`*.pyi`): no annotations in `.py` files. `@overload`s put `info=False`
(default) first. `_cachedmethod_unbound.__call__` keeps a receiver-less overload for
deprecated `@classmethod` use; `tests/test_classmethod.py` must stay type-clean. pyright
runs in `standard` mode with `reportUnnecessaryTypeIgnoreComment`.

## Tests

- `tests/__init__.py` holds `CacheTestMixin[Cls]`, `TimedCacheTestMixin` with its manual
  `Timer`, and the counted lock/condition. Test cases set `Cache = Cls`; shared tests
  build caches via `self.cache()` / `typed_cache()`. Objects pickled by name must be
  module-level.
- `test_func.py` calls decorators via `Callable[..., Any]`, so stub checks need concrete
  annotated tests without `# type: ignore`.
- `test_threading.py`: join with `TIMEOUT` and assert threads finished; its
  `WaitCondition` forces a contended `wait()`.
- Copy, deep-copy and pickle caches in a used state, with `pickle._Pickler` too: fresh
  caches and the C pickler hide recursion limits.
- On 3.13+ two deprecated `@classmethod` lines show as uncovered; the CI matrix covers
  them.
- Performance: `timeit`, best of 7, on a pinned core (`taskset`), never in a VM, against
  a worktree of the previous release; never trade documented hooks or semantics for
  speed.

## Code Review

- Reviews **amend `.github/copilot-review.md` in place** (header: date, commit, CI
  status, coverage, what was verified); no new files, dated sections or change
  summaries. A review changes nothing; fix only when asked.
- Findings are tables ordered High, Medium, Low, Info with columns
  `# | Priority | Location | Finding`, renumbered after changes and cross-referenced as
  "Code #3". **Resolved issues are removed**, never marked resolved.
- Keep it under 100 lines: one or two sentences per row, numbers only where they decide
  something, no rows that restate *Maintainer Decisions* or accepted design.
- Run `git status` and `git log` first, name the reviewed tree by its base commit plus
  "this review commit", and recheck old rows with a probe before keeping them. List only
  interpreters actually run and mark whatever could not be verified ("not run on 3.13").
- Porting from the 8.x line: try each commit on a scratch worktree of this branch, and
  port tests and docs only where a probe shows the behavior holds here. Leave out pickle
  docs and anything about `@classmethod` or outer decorators over `@cachedmethod`, which
  still work here.

## Maintainer Decisions (do not re-raise)

- Pickling and deep-copying objects that use `@cachedmethod` is supported (#417) and
  must keep working. `copy.copy()` of such an instance shares an active wrapper;
  accepted, and documented since #466.
- A shallow copy of a cache shares all attributes with the original, as
  `collections.UserDict.__copy__()` does; a subclass with mutable state of its own
  extends `__copy__()` (#473).
- Stacking `@cachedmethod` decorators is unsupported and untested.
- Class access to `@cachedmethod` (`Cls.method(obj, ...)`) builds and discards a
  `Wrapper` per call; accepted.
- A `condition` must provide the full `threading.Condition` interface, although only
  `wait()` and `notify_all()` are called. Do not propose relaxing the protocol.
- Timed caches freeze time while an iterator is suspended, as they always have; changing
  this would be a breaking change. `dict(cache)` on a timed cache may raise `KeyError`,
  which no class can prevent; the docs recommend `dict(cache.items())`.
