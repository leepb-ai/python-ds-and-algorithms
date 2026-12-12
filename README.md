# Python Data Structures and Algorithms

Small, standalone Python exercises exploring caches and a binary min-heap.
These files are learning drafts, not a packaged or production-ready library.

## Modules

| File | Exercise |
| --- | --- |
| `lru_cache.py` | An insertion-ordered cache with least-recently-used eviction and access counts. |
| `tracked_lfu_cache.py` | Least-frequently-used eviction with recency used to break ties. |
| `time_delay_cache.py` | A cache experiment with per-entry expiration times. |
| `min_heap_pq.py` | Array-backed min-heap insertion and sift-up. |

## Run an exercise

Requires Python 3.12 or newer for syntax used by the examples. Individual
files include demonstration code:

```bash
python lru_cache.py
python tracked_lfu_cache.py
python time_delay_cache.py
python min_heap_pq.py
```

The examples are still being developed; some scripts or operations may need
finishing before they run cleanly. In particular, the heap currently
demonstrates insertion rather than a complete priority-queue API.

## Layout

```text
.
├── lru_cache.py
├── min_heap_pq.py
├── time_delay_cache.py
└── tracked_lfu_cache.py
```
