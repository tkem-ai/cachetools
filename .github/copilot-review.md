# Code Review — cachetools 8.0.5

**Date:** 2026-12-20, `__version__` 8.0.5, changelog dated 2026-12-01
**Reviewed:** `develop` at `b8a9bd9` "Prepare v8.0.5.", tagged `v8.0.5`, plus the review
commits; `master` is level with `develop`. Of the reports since, #490 and #493 are
verified below; PRs #491 (closed) and #492 (docs) were not reviewed.

**CI status:** `tox -p auto` passes on CPython 3.14.4 (500 tests, pyright 0 errors, 0
warnings), `py` on 3.11.15 and 3.12.13; PyPy and 3.13 not run here. Actions is green for
`b8a9bd9` and for the last review commit on `master` (3.11–3.15, 3.13t–3.15t, PyPy 3.11).
**Coverage:** 100% on 3.11 and 3.12; 3.14 lacks `_descriptor.py:36`.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | High | `func.py:22` `_cache` | Each `cachetools.func` decorator builds its cache when it is called with its arguments, not when it is applied, so a decorator object used for two functions gives them one cache: with `memoize = lru_cache(maxsize=64)`, `get_group(1)` returns the result of `get_user(1)`. All five decorators do this, in every release tried back to 1.1.6, `functools.lru_cache` does not; building the cache per decorated function fixes it and passes suite, doctest and pyright. |
| 2 | Medium | `_cachedmethod.py:138` `_wrapper` | `update_wrapper()` runs after `_MethodDescriptor.__init__()`, so a `@cachedmethod` applied to another one (stacked, or to `Base.__dict__["f"]` in a subclass) takes over the inner descriptor's state: only the inner cache is used and `info=True` is lost, silently, where 7.3.6 gave a two-level cache (since 8.0.0; #420 was the `@cached` counterpart). Updating first in `__init__()` makes the call raise the documented `TypeError` and passes the suite, in which nothing stacks the decorator. |
| 3 | Medium | `_cached.py:32`, `_cachedmethod.py:31` `_WrapperBase` | `update_wrapper()` copies a `cache_clear` or `cache_info` attribute of the wrapped callable into the wrapper's `__dict__`, where it shadows the wrapper's own methods: over a Python-level memoizer (on PyPy that includes `functools.lru_cache`) `cache_clear()` clears only the inner cache and `cache_info()` reports it, where 7.3.6 was right for `@cached` (#420 covered the attributes). Removing both names after `update_wrapper()` fixes it and passes the suite, on PyPy as well. |
| 4 | Low | `Cache.__delitem__` with `getsizeof` | Float sizes leave a rounding residue in `currsize` once the cache is empty (1.7e-16 after sizes 0.2, 0.4 and 0.3 at `maxsize=1`), and an item of size `maxsize` then raises `KeyError("LRUCache is empty")` from `__setitem__` or a decorated call until `clear()`: all classes, 7.3.6 and 4.2.4 too. Setting `currsize` to 0 when the size dict becomes empty fixes it for four bytecode instructions per sized delete and passes the suite. |
| 5 | Low | `_descriptor.py` `_Unbound.__pop_receiver` | The receiver's name is set to `""` before the signature is read, so concurrent first calls of `Cls.method(self=obj)` can raise `TypeError` ("without an instance"). With eight threads behind a barrier, 84 of 300 rounds failed at a 1 µs switch interval on 3.14 (102 on 3.11), none of 2000 at the default; on free-threaded 3.13 to 3.15, 52 to 72 of 1200 calls failed at the default interval, on PyPy 74. Reported with open PR #490, whose fix was not reviewed here. |
| 6 | Low | `func.py:30` `_cache` | With `maxsize=0` nothing is ever stored, but callers of a pending key still wait and then run one by one: four threads calling a 0.2 s function take 0.8 s against 0.2 s with `functools.lru_cache` and with 5.5.2. Passing no `condition` for `maxsize=0` restores that and passes the suite (`@cached(condition=...)` serialises callers likewise when a result is too large to store). |
| 7 | Low | `RRCache.__init__` | The default `choice` is a method of the `random` module's hidden `Random` instance, which a deep copy or pickle of the cache clones: an empty `RRCache` pickles to 3992 bytes against 156 for `LRUCache`, and the clones ignore `random.seed()` and evict in step with each other (7.3.6 too). A class-level default, with the instance attribute set only for a custom `choice`, fixes it and passes the suite, on PyPy as well. |
| 8 | Low | `TTLCache.__setstate__` (`__init__.py:651`) | The final `expire(self.timer())` calls the timer while the object graph is still being rebuilt, so an object that owns a `TTLCache` and passes its own bound method as `timer` cannot be deep-copied or pickled (`AttributeError` from the half-restored owner, 7.3.6 too, `TLRUCache` is fine). Without that call, expiry stays lazy as everywhere else and the suite passes. |
| 9 | Low | `_decorator.py:92, 214` condition variants | A pending key can outlive its call, and other threads calling it then block for good: after an asynchronous exception (Ctrl-C, a signal-based timeout) between the first locked block and the `try` (12% of the interrupts on a fast function), and in a child forked while another thread computes, which hangs where `functools.lru_cache` and 5.5.2 return. `cachetools.func` has run this code on every call since 6.0. |
| 10 | Info | `Cache` (inherited `items()` / `values()`) | Iterating either view (or `dict(cache)`, or comparing caches with `==`) reads through `__getitem__` and counts as a use of every item; `keys()`, `in` and `repr()` do not. In practice only `LRUCache` is affected (it then evicts in insertion order, as documented): `TTLCache` and `TLRUCache` only while they evict by least recent use, `LFUCache` only in ties, the other classes not at all; reading without counting as a use would be a potentially breaking change. |

## Performance

CPython 3.14.4, ns per operation, best of 7 (`timeit`, one pinned core, about ±5%),
measured 2026-11-15 on bare metal with `.github/copilot-bench.py`. Caches hold 100
items (`maxsize=100` for evicting inserts, new keys from `itertools.count()`, 20 ns
included); decorators use `LRUCache(1024)`, method calls include the attribute lookup
(`obj.method(1)`).

| Operation | `dict` | `Cache` | `LRU` | `LFU` | `TTL` | `TLRU` |
|---|---|---|---|---|---|---|
| get hit | 13 | 27 | 65 | 143 | 180 | 184 |
| contains | 13 | 36 | 36 | 36 | 135 | 137 |
| get miss (`KeyError`) | 66 | 257 | 339 | 341 | 433 | 440 |
| set, existing key | 14 | 66 | 107 | 173 | 435 | 662 |
| set, evicting | 111 | 336 | 396 | 492 | 1152 | 1674 |

| Decorator call | hit | evicting miss |
|---|---|---|
| `@cached` | 247 | 1337 |
| `@cached(lock=Lock())` | 326 | 1599 |
| `@cached(condition=Condition())` | 425 | 2076 |
| `@cached(lock=lock, condition=Condition(lock))` | 369 | 1946 |
| `@cached(info=True)` | 292 | 1401 |
| `@cached` on a method (bound) | 365 | |
| `@cachedmethod` | 331 | 1472 |
| `@cachedmethod(condition=...)` | 616 | 2392 |
| `@cachedmethod(info=True)` | 375 | 1537 |
| `cachetools.func.lru_cache` | 408 | 1873 |
| `functools.lru_cache` (C) | 28 | 82 |

`FIFOCache` evicting 413, `RRCache` 556, `Cache` update with `getsizeof` 132;
`hashkey(1, 2, 3)` 46, `hashkey(1, 2, a=3)` 212, `typedkey(1, 2, 3)` 155. `copy.copy()`
of 1000 items, in µs: `dict` 2.4, `Cache` 2.8, `FIFOCache` 36, `LRUCache` 36, `LFUCache`
80, `RRCache` 7, `TTLCache` 214, `TLRUCache` 246. `list()` of 1000 items: 3.7 for the
untimed cache classes, `TTLCache` 195, `TLRUCache` 197; `list(c.items())`, one run on
2026-11-28 like the lock-plus-condition row: `Cache` 53, `LRUCache` 115, `LFUCache` 273,
`TTLCache` 430, `TLRUCache` 440 (1000-item rows differ by up to 15% between runs). The
condition and `func.lru_cache` rows and the class-call figure are from 2026-11-25 (best
of three runs; the other decorator rows agree within 4%). The `TTLCache` existing-key
and copy figures are from 2026-11-30 (best of three runs, after #489). Timed-cache hit
and contains figures vary by 20 ns between processes.

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Low | `Cache.popitem` (inherited) | Used directly, `Cache` evicts through `next(iter(dict))`, which on CPython skips every entry deleted from the front since the dict was last resized: in a VM (unmeasured otherwise) an evicting insert took 0.7 µs at `maxsize` 1000, 12 µs at 100 000 and 100 µs at 1 000 000, flat for `FIFOCache` and on PyPy. No constant-time fix is apparent without an order structure, but the docs could point to `FIFOCache`, which evicts in the same order unless items are updated. |
| 2 | Info | `_cachedmethod.py` `_WrapperBase` properties | A `@cachedmethod` hit costs 331 ns against 247 for `@cached`: the user's `cache(self)` is called on every call and the key goes through `functools.partial`. First call on a new instance 1967 ns, class call 2249. Through a special method (`__call__`, `__getitem__`), as through the class or `super()`, every hit rebuilds and discards the wrapper, since these lookups bypass the instance dict: 262 to 304 bytecode instructions against 53. |

## Type Stubs

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | Two names that exist at runtime are not declared: `Cache.__copy__`, so the `super().__copy__()` of the docs' `EvictionLog` example is an error in pyright and mypy, and the `keys` submodule, so `cachetools.keys.hashkey` after `import cachetools` is one, too. `def __copy__(self) -> Self: ...` on `Cache` and `from . import keys as keys` fix them, with pyright still at 0 errors, 0 warnings. |
| 2 | Low | mypy rejects a non-literal `info`, e.g. `@cached(cache={}, info=DEBUG)` with `DEBUG: bool` ("No overload variant", and the function becomes untyped), for `cachedmethod` as well. pyright accepts it. |
| 3 | Info | More false errors: overriding `getsizeof` as an instance method (declared a `staticmethod`), the docs' own `with get_pep.cache_lock:` (declared optional) and `f.cache.expire()` (`cache` is a plain `MutableMapping`) in both checkers, and `@staticmethod` over `@cached` or a `cachetools.func` wrapper called through an instance in mypy ("Too many arguments"). |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | No test guards the documented `LRUCache` behavior that iterating `items()` or `values()` leaves it discarding in insertion order (#493, open PR #494): with both views reading the data directly for one run, only `test_timed_iter_atomic` fails, for `TTLCache` and `TLRUCache`. |
| 2 | Low | No unit test overrides `popitem()`, `expire()` or `__delitem__`: with every `popitem()` deleting directly instead of through `del self[key]`, or with `TLRUCache`, `len()`, `repr()` and `currsize` calling the class's own `expire()`, suite and doctest pass. Overridden `popitem()` and `TTLCache.expire()` are noticed by the doctests alone. |
| 3 | Low | Also unguarded, each checked by reverting it for one run: the `_kwmark` separator and the sorting of keyword arguments in all four key functions, the `TLRUCache` heap clean-up (`test_ttu_heap_cleanup` never triggers it), an `LFUCache` update incrementing the use count (only refreshing recency passes) and `cache_info().currsize` with `getsizeof` (`len(cache)` passes). |
| 4 | Info | `test_self_keyword` (#451) covers the default `@cached` and `@cachedmethod` wrappers and the class call only, not the lock, condition and `info` variants. |
| 5 | Info | The pickle tests cover protocols 2 to 5 with the C pickler only, which without the #474 fix fails on 3.11 alone (checked by removing it for one run on 3.11 and 3.14). Elsewhere only the deep-copy arms guard it (`test_lfu_copy_use_counts`, `TTLCacheTest.test_deepcopy_maxsize`). Pickling with `pickle._Pickler` as well fails without the fix on 3.14, too. |

## Docs (`docs/index.rst`)

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | Neither `README.rst` nor the docs say that cachetools ships its own stubs. With typeshed's `types-cachetools` (still published, for 7.0) installed next to 8.0.5, mypy and pyright use those instead: importing `CacheInfo` is an error and calls of decorated functions go unchecked. |
| 2 | Low | The `Cache` description names `__getitem__`, `__setitem__` and `__delitem__` as the methods a subclass with its own bookkeeping overrides, but not `clear()`, which since 7.0.2 calls neither them nor `popitem()`. An order-tracking subclass written to the docs then raises `KeyError` from `__setitem__` after `clear()` or `cache_clear()`. |
| 3 | Info | Not documented: `TLRUCache` neither stores an item whose `ttu` result is not later than `timer()` nor keeps an existing item with that key, and the decorators return a result too large for the cache without caching it. Two 8.0.0 changes lack a `versionchanged` note: `@cachedmethod` must be applied in the class body, and `@cached` wrappers are objects, so a `functools.wraps` decorator on top no longer forwards `cache_info()` and `cache_clear()` (as with `functools.lru_cache`) and recursion through a wrapper ends at depth 331 instead of 496 on 3.11. |
