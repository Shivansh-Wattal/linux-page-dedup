# Page sharing and deduplication in the Linux kernel

Two new system calls for Linux **6.19.3** (x86-64) that let two buffers in one process use the same physical memory:

| Syscall | Number | What it does |
|---|---|---|
| `map_phase` | 500 | Shares pages **up front**: when buffer 1 gets a page, buffer 2 gets the same one. |
| `dedup_pages` | 501 | Shares pages **afterwards**: finds pages with equal content and keeps one copy. |

After `dedup_pages`, a write to a shared page triggers the kernel's normal copy-on-write, so neither buffer can see the other's later changes.

## Memory layout before and after

The letter is the content of each page. The two buffers have 8 pages between them, but only 4 different contents.

**Before:** every page has its own physical frame, so 8 frames are in use.

```mermaid
---
config:
  layout: dagre
---
flowchart LR
    subgraph abuf["Buffer 1"]
        a0["page 0: A"]:::cA
        a1["page 1: B"]:::cB
        a2["page 2: C"]:::cC
        a3["page 3: A"]:::cA
    end
    subgraph bbuf["Buffer 2"]
        b0["page 0: A"]:::cA
        b1["page 1: B"]:::cB
        b2["page 2: D"]:::cD
        b3["page 3: C"]:::cC
    end
    subgraph ram["Physical memory"]
        fa0["A"]:::cA
        fa1["B"]:::cB
        fa2["C"]:::cC
        fa3["A"]:::cA
        fb0["A"]:::cA
        fb1["B"]:::cB
        fb2["D"]:::cD
        fb3["C"]:::cC
    end
    a0 --> fa0
    a1 --> fa1
    a2 --> fa2
    a3 --> fa3
    b0 --> fb0
    b1 --> fb1
    b2 --> fb2
    b3 --> fb3
    classDef cA fill:#9CC2FF,stroke:#1F2A3D,color:#0E1726
    classDef cB fill:#8FD9BE,stroke:#1F2A3D,color:#0E1726
    classDef cC fill:#F6C48A,stroke:#1F2A3D,color:#0E1726
    classDef cD fill:#DDB3EE,stroke:#1F2A3D,color:#0E1726
```

**After `dedup_pages`:** equal pages share one read-only frame, so 4 frames are in use and 4 are freed. The call returns 4, the number of mappings it redirected.

```mermaid
---
config:
  layout: dagre
---
flowchart LR
    subgraph abuf["Buffer 1"]
        a0["page 0: A"]:::cA
        a1["page 1: B"]:::cB
        a2["page 2: C"]:::cC
        a3["page 3: A"]:::cA
    end
    subgraph bbuf["Buffer 2"]
        b0["page 0: A"]:::cA
        b1["page 1: B"]:::cB
        b2["page 2: D"]:::cD
        b3["page 3: C"]:::cC
    end
    subgraph ram["Physical memory"]
        fA["A (shared by 3)"]:::cA
        fB["B (shared by 2)"]:::cB
        fC["C (shared by 2)"]:::cC
        fD["D"]:::cD
    end
    a0 --> fA
    a1 --> fB
    a2 --> fC
    a3 --> fA
    b0 --> fA
    b1 --> fB
    b2 --> fD
    b3 --> fC
    classDef cA fill:#9CC2FF,stroke:#1F2A3D,color:#0E1726
    classDef cB fill:#8FD9BE,stroke:#1F2A3D,color:#0E1726
    classDef cC fill:#F6C48A,stroke:#1F2A3D,color:#0E1726
    classDef cD fill:#DDB3EE,stroke:#1F2A3D,color:#0E1726
```

## How it works

### `map_phase`: share on the first fault

Memory from `mmap` has no physical pages until it is first touched. `map_phase` only records the two buffers. The work happens in the page fault handler, `do_anonymous_page()`:

```mermaid
flowchart TD
    A[Page fault in anonymous memory] --> B{Address in<br/>buffer 1?}
    B -- no --> C[Handle as usual]
    B -- yes --> D{Read or write?}
    D -- write --> E[Allocate a page<br/>and map it in buffer 1]
    D -- read --> F[Map the zero page<br/>in buffer 1]
    E --> G{Matching page in<br/>buffer 2 still empty?}
    F --> G
    G -- yes --> H[Map the same page<br/>in buffer 2]
    G -- no --> I[Leave buffer 2 alone]
```

Until `dedup_pages` runs, pages shared this way are writable from both buffers: a write to one shows up in the other.

### `dedup_pages`: merge equal pages

```mermaid
sequenceDiagram
    participant P as Process
    participant K as dedup_pages
    participant M as Page tables
    P->>K: dedup_pages(buf1, buf2, size, 0)
    K->>K: Block page faults in this process
    K->>M: Write-protect every page in both buffers
    loop every pair of pages
        K->>K: Compare the contents
        opt contents are equal
            K->>M: Point the second address at the first page
            K->>K: Drop the duplicate page
        end
    end
    K-->>P: Number of merged mappings
    Note over P,M: Later
    P->>M: Write to a shared page
    M-->>P: Copy-on-write: the writer gets a private page
```

Write-protecting **before** comparing matters. Otherwise another thread could change a page after the comparison, and the merge would silently lose that write.

### Life of a page

```mermaid
stateDiagram-v2
    [*] --> Empty: mmap
    Empty --> Private: first write
    Empty --> SharedWritable: first write to buffer 1<br/>after map_phase
    Private --> SharedReadOnly: dedup_pages<br/>finds an equal page
    SharedWritable --> SharedReadOnly: dedup_pages
    SharedReadOnly --> Private: write<br/>(copy-on-write)
```

## The patches

The work is split into two patches. **This repository contains only the second one.**

| Patch | Contents | Included |
|---|---|---|
| `0001` | The original implementation of both syscalls | No |
| [`0002`](0002-Assignment-done-Testcases-passed.patch) | Fixes and small improvements on top of `0001` | Yes |

> [!IMPORTANT]
> `0002` changes code that `0001` adds, so it does not apply to a clean 6.19.3 kernel. Apply `0001` first.

Together, the two patches change these files:

| File | What changes |
|---|---|
| `arch/x86/entry/syscalls/syscall_64.tbl` | Registers syscalls 500 and 501 |
| `kernel/sys.c` | Both syscalls and the merge logic |
| `mm/memory.c` | The page fault hook |
| `include/linux/mm_types.h`, `kernel/fork.c` | Per-process tracking of the two buffers |

<details>
<summary><b>What 0002 fixes</b></summary>

| Problem in 0001 | Effect | Fix |
|---|---|---|
| Buffer 2 was checked using buffer 1's address | Valid calls failed when buffer 1 was mapped below buffer 2 | Check the right address |
| `MM_ANONPAGES` was lowered on every merge | `Bad rss-counter state` in `dmesg` at exit | Leave the counter alone: the address is still mapped |
| Pages were compared while still writable | A write by another thread could be lost | Write-protect first, then compare |
| The fault hook used the page after unlocking it | Possible use-after-free | Hold a reference, and skip pages that were already released |
| The second buffer was looked up without `mmap_lock` | Unsafe access to a VMA that may be going away | Retry the fault under `mmap_lock` |
| Tracking lived in `task_struct` | Leaked into child processes and new programs, hidden from other threads | Moved to `mm_struct`, reset on `fork` and `exec` |
| Buffer 2 could have no `anon_vma` | A child process could read zeros from buffer 2 after `fork` | Create the `anon_vma` |
| Arguments were barely checked | Unaligned, overlapping or file-backed buffers were accepted | Return `EINVAL` |
| The O(n²) loop never yielded | Could stall a CPU, and could not be killed | Reschedule, and stop on a fatal signal |

It also makes `dedup_pages` return the number of merged mappings, rejects unknown `flags`, keeps huge pages out of tracked buffers and turns the per-fault log messages into `pr_debug`.

</details>

## Usage

### Build a patched kernel

Start from a Linux 6.19.3 source tree that already has `0001` applied:

```bash
git apply /path/to/this/repo/0002-*.patch
make olddefconfig
make -j"$(nproc)"
```

Leave `CONFIG_DEBUG_VM` **off** (see [Limitations](#limitations)), and boot the result in a virtual machine, not on a computer you depend on.

### Call it from C

```c
#include <string.h>
#include <sys/mman.h>
#include <sys/syscall.h>
#include <unistd.h>

int main(void)
{
    size_t size = 4 * sysconf(_SC_PAGESIZE);
    char *a = mmap(NULL, size, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    char *b = mmap(NULL, size, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

    memset(a, 'x', size);
    memset(b, 'x', size);

    /* All 8 pages are equal, so 7 mappings are merged. */
    long merged = syscall(501, a, b, size, 0);

    b[0] = 'y';              /* copy-on-write: a[0] is still 'x' */
    return merged == 7 && a[0] == 'x' ? 0 : 1;
}
```

Both syscalls take `(addr1, addr2, size, flags)`:

- Addresses and size must be multiples of the page size, and the buffers must not overlap.
- Each buffer must be private anonymous memory inside a single mapping.
- `flags` must be 0.

On failure they return -1 and set `errno` to `EINVAL` (bad arguments) or `EINTR` (killed while waiting or working).

## Test results

| Check | Result |
|---|---|
| `0001` passes the assignment's test cases | Passed, as recorded in its commit message |
| `0001` and `0002` apply in order to the affected 6.19.3 code | Passed |
| New code in `0002` compiles without warnings (`-Wall -Wextra`) | Passed against 6.12 headers, with small shims for newer or internal functions |
| Full 6.19.3 kernel build with both patches | **Not run yet** |
| Both syscalls with `0002`, on a running kernel | **Not run yet** |

## Limitations

- **Shared pages cannot be swapped out or migrated reliably.** The kernel finds the users of an anonymous page through a single recorded position, and a page shared between two addresses has two. KSM, the kernel's own deduplication, uses a separate structure to solve this.
- **`CONFIG_DEBUG_VM` kernels will crash** with a `BUG` when a page is shared, because that option checks exactly this rule.
- **Sharing from `map_phase` is not permanent.** `fork`, `dedup_pages` or some `mprotect` calls make the next write private. A page that is *read* before it is written is not shared either, because both buffers start with the zero page.
- **Only faults in buffer 1 are mirrored.** If buffer 2 is touched first, that page stays separate.
- **One pair of buffers per process.** A new `map_phase` call replaces the old pair. Tracking continues after `munmap`, so a new mapping at the same address would be mirrored too.
- **Pass `dedup_pages` the same buffers as `map_phase`.** If a page is also shared with a buffer outside the call, that buffer keeps write access to it.
- **`dedup_pages` is O(n²)** in the number of pages and blocks page faults in the process while it runs, so it suits small buffers.
- **Huge pages are skipped,** as are pages that may be pinned for device I/O.
