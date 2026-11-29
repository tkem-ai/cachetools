# Code Review — cachetools 7.3.5 (unreleased)

**Date:** 2026-11-29
**Reviewed:** `dev/v7.3.x` at `ed3f0a6` ("Prepare v7.3.5.", `__version__` 7.3.5, not
tagged, changelog heading "UNRELEASED"), plus this review commit. Since `v7.3.4` only
tests and docs changed.

**CI status:** `tox -p auto` passes on CPython 3.14.4 (469 tests, pyright 0 errors, 0
warnings); `py` also passes on 3.10.20, 3.11.15 and 3.12.13. PyPy and 3.13 not run
here. GitHub Actions is green for `ed3f0a6`.

**Coverage:** 100% except `_cachedmethod.py:22` and `_descriptor.py:79` on 3.14 and six
other lines of the deprecated `@classmethod` path on 3.10 to 3.12; CI covers both.

**Verified:** Code rows by a probe script on this tree unless marked, the Type Stubs
rows by `tox -e pyright` only (#2 probed), the rest by reading; performance by one
pinned run of the 8.x line's benchmark script, which this branch does not carry.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Medium | condition variants of `@cached` / `@cachedmethod`, `cachetools.func` | A call that re-enters itself with the same key in the same thread waits on its own pending marker forever: `@cached(condition=...)` and `func.lru_cache` both hung in a probe. This needs a function that recurses on equal arguments, which is rare. Fixed on the 8.x line in 8.0.3, not ported here, and untested. |
| 2 | Info | `_cachedmethod.py` condition variants | Pending sets are per instance, so two instances sharing one cache and condition do not coordinate pending keys. |
| 3 | Info | `Cache` (inherited `items()` / `values()`) | Iterating either view (or `dict(cache)`) counts as a use of every item, which in practice changes `LRUCache` eviction order; documented since 7.3.4. |
| 4 | Info | `Cache.__copy__` | A shallow copy takes attributes from `__dict__` only, so those a subclass declares in `__slots__` are missing from the copy (`AttributeError`), where `copy.deepcopy()` keeps them. |
| 5 | Info | `_descriptor.py` `_Unbound.__call__` | A wrong receiver (`Cls.method(1)`) raises `TypeError` "No `__dict__` attribute on 'int' instance" with `info=True`; with `info=False` it warns (`DeprecationWarning`) and fails inside `cache(self)`. |
| 6 | Info | `cachedmethod` with a non-mapping `cache(self)` | `None` fails on the first call with `TypeError` from the subscript; `cache_info()` reports "must return a mutable mapping". |
| 7 | Info | `RRCache` | A deep-copied `RRCache` with the default `choice` gets a clone of the `random` module's generator and replays its sequence. |
| 8 | Info | `_MethodDescriptor._lookup`, `LFUCache._Link.keys`, `_Unbound` creation | Not rechecked for this commit: a pickle loaded while `Cls.method` is patched yields the patched attribute; an `LFUCache` pickled with 7.2.8 or earlier fails on first use; lazy `_Unbound` creation is unsynchronized (benign). |

## Performance

CPython 3.14.4, ns per operation, best of 7 (`timeit`, one pinned core, about ±5%),
one run on 2026-11-29. Caches hold 100 items (`maxsize=100` for evicting inserts, new
keys from `itertools.count()`, 20 ns included); decorators use `LRUCache(1024)`.

| Operation | `dict` | `Cache` | `LRU` | `LFU` | `TTL` | `TLRU` |
|---|---|---|---|---|---|---|
| get hit | 13 | 27 | 66 | 141 | 182 | 182 |
| contains | 13 | 36 | 36 | 36 | 136 | 136 |
| get miss (`KeyError`) | 68 | 259 | 338 | 339 | 437 | 436 |
| set, existing key | 14 | 65 | 108 | 178 | 414 | 654 |
| set, evicting | 113 | 338 | 396 | 492 | 1134 | 1593 |

| Decorator call | hit | evicting miss |
|---|---|---|
| `@cached` | 263 | 1376 |
| `@cached(lock=Lock())` | 333 | 1580 |
| `@cached(condition=Condition())` | 431 | 2056 |
| `@cached(lock=lock, condition=Condition(lock))` | 351 | 1902 |
| `@cached(info=True)` | 283 | 1393 |
| `@cachedmethod` | 600 | 1934 |
| `@cachedmethod(condition=...)` | 807 | 2700 |
| `@cachedmethod(info=True)` | 506 | 1834 |
| `cachetools.func.lru_cache` | 379 | 1873 |
| `functools.lru_cache` (C) | 29 | 86 |

`FIFOCache` evicting 407, `RRCache` 562, `Cache` update with `getsizeof` 131;
`hashkey(1, 2, 3)` 92, `hashkey(1, 2, a=3)` 255, `typedkey(1, 2, 3)` 436. `list()` of a
1000-item `TTLCache` or `TLRUCache` costs 200 µs against 3.8 for the untimed classes.

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Info | `TTLCache.__setitem__` / `popitem` (and `TLRUCache`) | An evicting insert costs 1134 ns against 396 for `LRUCache` (TLRU 1593): `expire()` runs twice and `del self[key]` re-checks expiry. Skipping these would let a direct `popitem()` return an expired item or hide evictions from `__delitem__` overrides. |
| 2 | Info | `_cachedmethod.py` `Wrapper.__call__` | A `@cachedmethod` hit costs 600 ns against 263 for `@cached`, and 506 with `info=True`: only the `info=False` descriptors derive from `_ClassMethodDescriptor`, kept for deprecated `@classmethod` use. First call on a new instance 2525 ns, class call 2749. |
| 3 | Info | `LFUCache.__touch` | A hit that moves its key to the next use-count link costs 236 ns against 141 for a key alone in its link. Evicting inserts stay flat with size: 538 ns at `maxsize` 10 000, 558 at 100 000. |
| 4 | Info | `cachetools.func` | An `lru_cache` hit costs 379 ns against 29 for `functools.lru_cache`: condition and `info=True` on every call. Passing the lock separately since #485 saves about 60 ns of that (436 at 7.3.2). |
| 5 | Info | `keys.typedkey` | 436 ns against 92 for `hashkey(1, 2, 3)`: two `_HashedTuple` allocations and a generator. Rarely hot. |

## Type Stubs

| # | Priority | Finding |
|---|----------|---------|
| 1 | Info | `_cachedmethod_unbound.__call__` keeps a receiver-less overload for deprecated `@classmethod` calls, so a missing instance on `Cls.method(arg)` is not reported. The receiver is positional-only, so `Cls.method(self=obj, ...)` works at runtime but needs `# type: ignore`. |
| 2 | Info | `@cached(info=False)` wrappers have `cache_info = None` at runtime, which `_cached_wrapper` does not declare. |
| 3 | Info | `@classmethod` over `@cached` or `func.*_cache` reports a false "Argument missing" error. |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | A `self` keyword argument (#451) is tested on the unlocked variant only (`test_classmethod.py` `test_self_keyword`), so the positional-only receiver of the other five `Wrapper.__call__` variants is unguarded. |
| 2 | Low | `UnboundMethodTest` covers class access for the unlocked variants only, not for `lock` or `condition`. |
| 3 | Info | The pickle tests use the default protocol and the C pickler only, which without the #474 fix fails on 3.11 alone (checked on the 8.x line, same code); elsewhere only the deep-copy arms guard it. |

## Docs (`docs/index.rst`)

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | The `@cachedmethod` docs do not say that class access (`Cls.method`) yields a callable without `cache_clear()` / `cache_info()`, or that deep-copying an instance resets its `cache_info()` counters. |

## Changelog

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | The fix for methods taking a `self` keyword argument (#451) appears in no section; it shipped in 7.2.8 for instance calls and in 7.3.0 for `@classmethod` use. |
| 2 | Info | The 7.3.0 `LFUCache` entry names the implementation (``OrderedDict``), not the documented change that ties now discard the least recently used item. |
| 3 | Info | The 7.3.5 heading reads "(UNRELEASED)" and needs the release date before tagging. Its two lines cover the docs and test commits since 7.3.4. |
