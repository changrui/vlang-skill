# V C FFI — mmap, SIMD, and Low-Level System Calls

Demonstrates V's C interop for performance-critical code: memory-mapped I/O, SIMD float parsing, and multi-threaded aggregation.

## When to load
- Task involves V calling C syscalls (mmap, pthread, etc.)
- Need to bridge V ↔ C for performance-critical code paths
- Working on competitive programming / algorithm challenges in V

## Prerequisites
- V 0.5.1+ compiler at `~/v`
- GCC/Clang installed on the system
- C source file compiled to `.o` before V compilation

## 1. Including C Headers

```v
#include <sys/mman.h>
// or for local headers:
#include "my_lib.h"
```

`#include` at the top of a `.v` file injects `#include` directly into the generated C code. This is the ONLY way to include C headers in V 0.5.2.

**Key point:** `#include` goes at the TOP LEVEL of the `.v` file, NOT inside `#[...]` attributes. V 0.5.2 does NOT support `#[include: '...']` syntax.

## 2. Declaring C Functions

```v
// Syntax: fn C.func_name(params) ReturnType
// NO colon before return type! NO named params with `:` syntax!
fn C.mmap(addr voidptr, len u64, prot i32, flags i32, fd i32, offset i64) voidptr
fn C.munmap(addr voidptr, len u64) i32
fn C.mlock(addr voidptr, len u64) i32
```

**CRITICAL syntax rules:**
- Return type has NO colon: `voidptr` not `: voidptr`
- Parameters use `name type` (named) or just `type` (unnamed) — BOTH work
- C functions are accessed via `C.` prefix: `C.mmap(...)`
- For variadic C functions: use `...int` for the variadic part

## 3. Linking External C Code — TWO Working Methods

### Method A (RELIABLE): `#include` the C source + `@[c_extern]` declaration
This is the method that ACTUALLY works in V 0.5.2. `#flag ./x.o` does
NOT link (it silently fails with "cannot call a function that does not have a
body"). Instead, embed the C source directly into the generated C:

```v
#include <sys/mman.h>
#include "/abs/path/to/c_simd.c"   // absolute path, NOT relative

fn C.mmap(addr voidptr, len u64, prot i32, flags i32, fd i32, offset i64) voidptr
fn C.munmap(addr voidptr, len u64) i32

// The C definition comes from the #include above. @[c_extern] tells V that
// this symbol is provided by external C (already defined), so V does NOT emit
// a stub for it.
@[c_extern]
fn C.simd_parse_float_fast(buf &u8, len int) f32
```

Then call it as `C.simd_parse_float_fast(addr + pos, len)` inside `unsafe {}`.

### Method B (fragile, usually fails): `#flag` object linking
```v
#flag ./c_simd.o          // <-- does NOT link in 0.5.2; symbol stays undefined
fn simd_parse_float_fast(buf &u8, len int) f32
```
Empirically `#flag /abs/c_simd.o` and `#flag @VMODROOT/c_simd.o` BOTH fail
to link on this build. Prefer Method A.

**Compile sequence (Method A):**
```bash
# No separate gcc step needed — the .c is #included and compiled by V's gcc pass
v -cc gcc -cflags '-O3 -march=native -ffast-math' -o bin/app main.v
```

## 3b. CRITICAL: C signature must match V's generated pointer type
V declares `&u8` as `unsigned char*` in generated C. If your `.c` function
uses `const unsigned char*`, the C compiler errors with:
```
conflicting types for 'simd_parse_float_fast'; have 'f32(u8*, int)'
  previous definition with type 'float(const unsigned char*, int)'
```
**Fix: drop `const` in the C signature** → `float simd_parse_float_fast(unsigned char* buf, int len)`.
Also keep the `.h` declaration in sync (same non-const signature).

## 4. Casting void* to V Types

```v
// Cast C mmap return to V byte pointer
data := unsafe { cast(&u8 addr) }
```

`void*` from C must be cast via `unsafe { cast(Type ptr) }`. V 0.5.2 does NOT allow direct `void*` → slice conversion.

**Common casts:**
- `&u8` — pointer to byte (for mmap'd data)
- `&char` — pointer to char (for C strings)
- `voidptr` — opaque pointer (pass back to C)

## 5. Platform Conditionals

```v
$if windows {
    // Windows-only code
} $else {
    // Unix/POSIX code
}
```

V 0.5.2 uses `$if` for compile-time platform conditionals, NOT `#[cfg(...)]` attributes. Available conditionals: `$if windows`, `$if linux`, `$if macos`, `$if freebsd`, `$if openbsd`, `$if darwin`, `$if amd64`, `$if x64`, `$if tinyc`.

## 6. Mmap Pattern (Complete Recipe)

```v
#include <sys/mman.h>

fn C.mmap(addr voidptr, len u64, prot i32, flags i32, fd i32, offset i64) voidptr
fn C.munmap(addr voidptr, len u64) i32

const prot_read = 1
const map_shared = 0x01

fn mmap_file(path string) (&u8, int, voidptr) {
    fd := os.open_file(path, 'rb') or { panic('Failed: ' + path) }
    file_size := os.file_size(path)
    
    addr := C.mmap(voidptr(0), file_size, prot_read, map_shared, fd.fd, 0)
    if addr == 0 || addr == -1 { panic('mmap failed') }
    
    C.mlock(addr, file_size)  // Pin to memory
    fd.close()  // Close fd — mmap keeps mapping alive
    
    data := unsafe { cast(&u8 addr) }
    return (data, file_size.int, addr)
}
```

## 7. Calling C from V — Common Pitfalls

| Mistake | Fix |
|---------|-----|
| `fn C.mmap(...): voidptr` (colon before return) | Remove colon: `fn C.mmap(...) voidptr` |
| `#[cfg(unix)]` | Use `$if unix { }` instead |
| `#[include: '...']` | Use bare `#include '...'` at top level |
| `#[link: './lib.a']` | Use `#flag ./lib.a` instead (but see §3: `#flag x.o` does NOT link — use `#include`+`@[c_extern]`) |
| `data[pos]` on `&u8` pointer | Wrap in `unsafe { name[i] }` |
| `while cond { }` | Use `for cond { }` (V has no `while`) |
| `2166136261_u32` | Use `2166136261u` or cast with `.int` |
| Keyword args in C calls | Use positional: `C.mmap(voidptr(0), ...)` |
| `byte` type | Use `u8` (byte is deprecated in 0.5.2) |
| `MAX_CITIES` const name | Use `max_cities` (snake_case only) |
| `2166136261.uint` method call | Use `2166136261u` literal or `int(uint_val)` |
| `fn simd_...(buf &u8, len int) f32` (no C def) | Link fails: use `#include "x.c"` + `@[c_extern]` decl, NOT `#flag x.o` |
| C func uses `const unsigned char*` | Drop `const` → `unsigned char*` (conflicts with V's `u8*` = `unsigned char*`) |
| `f64.str(1)` / `f32.str(1)` | NO decimal arg in 0.5.2! Use `math.round(v*10)/10` + `int.str()`, or hand-roll fmt |
| `simd_parse_float_fast` "no body" | You used `#flag x.o` — switch to `#include "x.c"` + `@[c_extern]` |
| mmap with `C.NULL` vs `voidptr(0)` | Both work; `voidptr(0)` is fine, but `C.NULL` is clearer |
| Capturing city name at `\n` using `i - city_len` | `i` already past `;` — capture at `;` branch: `city = tos(addr+city_start, city_len)` |

## 8. Thread Communication Pattern

For inter-thread data exchange, use `spawn` + `map[string]T` (serializable) rather than channels with complex types:

```v
fn process_chunk_spawned(data &u8, data_len int, start int, end int) map[string]CityStats {
    mut agg := new_thread_agg()
    process_chunk(data, data_len, start, end, mut agg)
    return agg.to_map()
}

// In main:
mut results := []map[string]CityStats{}
for t in 0..num_threads {
    results << spawn process_chunk_spawned(data, size, start, end)
}
// Combine results...
```

**Why maps over channels with complex types?** V 0.5.2's `spawn` returns `[]T` via `.wait()`. Channels work but `spawn` + return is simpler for fan-out/fan-in.

## 8b. mmap thread-split MUST clamp `to` to `size` (SIGBUS pitfall)
When fanning the mmap'd buffer across threads, the chunk-end walk that snaps
`to` to the next `\n` CAN run `to` past EOF on the LAST split — and on
SMALL files it walks past the mapping entirely → **SIGBUS / bus error (core
dumped)**. The robust pattern:

```v
fn process_in_parallel(mf MMapFile, thread_count u32) map[string]CityStats {
	mut threads := []thread map[string]CityStats{}
	approx := mf.size / thread_count
	mut from := u64(0)
	mut to := approx
	for _ in 0 .. thread_count - 1 {
		// snap 'to' to next newline, but NEVER past the mapping
		unsafe {
			for mf.data[to] != `\n` && to < mf.size {
				to++
			}
		}
		threads << spawn process_chunk(mf.data, from, to)
		from = to + 1
		to = from + approx
	}
	to = mf.size          // <-- last chunk ends exactly at EOF, no walk past it
	threads << spawn process_chunk(mf.data, from, to)
	return combine_results(threads.wait())
}
```
Key: the **final** `to = mf.size` is set AFTER the loop (don't let the
in-loop walk compute the last boundary). Also `from = to + 1` can exceed
`size` when `to == size - 1`; guard with `if from < mf.size` before
spawning, or clamp `to` per-iteration. On a 41-byte file with 8 threads
the un-guarded version bus-error'd; the clamped version ran clean.

## 9b. High-performance 1BRC recipe (the "production" version)

A reference `v1brc.v` in the 1brc project hits **140-150 ms @ 100M rows**
and **1.6 s @ 1B rows (12.8GB) on 24 cores** — ~2.3x faster than the
naive `main.v`. The ALGORITHM is identical (mmap + spawn + lock-free
per-thread agg); the gap is entirely **system-layer optimization**:

1. **Integer temperature representation** — store temps as `i32` (25.8 → 258, i.e.
   ×10), do ALL math in integers (zero FP). `parse_temp` branches on
   len 3/4/5 and reads digits directly (`addr[start]-48`). This alone is
   several× faster than `f32` + a C float parser.
2. **`C.memchr` for `;` / `\n` scanning** — libc's memchr is SIMD-vectorized
   internally; calling it from V (`C.memchr(ptr, int(c), count)`) beats a
   hand-written byte-by-byte `for` loop by a wide margin. **Single biggest win.**
3. **Open-addressing hash table (pre-alloc'd array)** — `CityHashMap{ entries:
   []CityHashEntry{len: 4096} }` with linear probing. Zero heap alloc,
   cache-friendly. vs `map[string]T` (string key + hash + heap alloc = slow + fragmented).
4. **`hash_bytes` reads `u64` at a time** — one `&u64(addr[off])` load per 8 bytes
   of the city name, FNV mix, instead of a per-byte loop.
5. **Compile flags**: `-prod -skip-unused -no-bounds-checking -cflags
   "-std=c17 -march=native -mtune=native"`. The `-no-bounds-checking`
   switch (global) removes array bounds checks that `@[direct_array_access]`
   alone does NOT disable. (`-prod` also drops runtime asserts.)
6. **`MAP_POPULATE | MAP_SHARED` + `madvise(addr, size, MADV_SEQUENTIAL)`**
   at mmap time — pre-faults the page tables and tells the kernel the
   access is sequential, cutting page-fault stalls on a 12.8GB mapping.
7. **`runtime.nr_cpus()`** to auto-use ALL physical cores (don't hard-code 8).

Repro:
```bash
v -prod -cc gcc -skip-unused -no-bounds-checking \
   -cflags "-std=c17 -march=native -mtune=native" \
   -o bin/v1brc_user v1brc.v
./bin/v1brc_user measurements.txt    # auto-detects 24 cores
```

Lesson: for perf-critical V, the wins are memchr + integer math + open
addressing + bounds-check-off + mmap prefault — NOT micro-optimizing the
scalar float parse. See `templates/1brc_user.v` (the fast reference).

For short strings (2-5 chars like "5.8"), scalar unrolled loops beat SIMD. The real SIMD speedup in 1BRC comes from parallel LINE SCANNING (finding `;` and `\n` across lanes simultaneously).

See `c_simd.c` and `c_simd.h` in the 1brc project for a complete working example.

## 10. Compilation Flags

```bash
# Optimize for the host CPU
v -cc gcc -cflags '-O3 -march=native -ffast-math' -o bin/app main.v

# Disable garbage collection for maximum performance
v -cc gcc -cflags '-O3 -march=native -ffast-math -g0' -gc none -o bin/app main.v

# Generate intermediate C code for inspection
v -cc gcc -cflags '-O3' -o /tmp/app.c main.v  # -c flag for C-only
```

`-ffast-math` allows floating-point reordering (significant speedup for numeric workloads). `-march=native` enables CPU-specific instructions.
