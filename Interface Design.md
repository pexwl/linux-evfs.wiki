# Interface Design

## Temporary Inode and Block Tracking

### Rationale

During EVFS *inode* allocation, the inode is grabbed by the kernel itself with `i_ncount == 1`. The new inode is not linked to any directory entry, hence its `i_nlink == 0`. To avoid a link count consistency issue and to maintain the idea that EVFS inode should be temporary, it mimics a temporary inode by adding the inode to the orphan list and making it linkable.

When the device is unmounted, VFS expects the orphan inode list to be empty. To comply with it, EVFS needs its own tracking of those inodes it allocates if they're never freed before unmounting. This allows EVFS to free them and ensure the orphan list is empty before VFS finalize the device.

EVFS *block* allocation also needs similar mechanism to avoid a leaked block consistency issue. But VFS does not offer an 'orphaned block' mechanism. To resolve this, EVFS creates an orphaned inode during mount to allow it to link to any block EVFS creates. In the later part of this document, we will refer to it as the **global inode**. The global inode is the single source of truth that maps EVFS allocated blocks. There is no second structure to keep consistent with the file system, and the state is journaled and recovered by the file system like any other inode.

### Implementation

#### Temporary Inode Tracking

source code:
- `fs/evfs/tino.c`: helpers that initialize, finalize, track and untrack EVFS inodes.
- `include/linux/evfs.c`: structure definition for the temporary inode tracking structure.

##### Data Structure

The orphan table is a fixed-size chained hash table built on the kernel's
`<linux/hashtable.h>` helpers. It has `2^TINO_HTBL_BITS` buckets, and each entry is keyed by inode number. Each tracked inode embeds an `hlist_node` in `struct inode`, so tracking an inode requires no additional allocation. An operation hashes its key to a bucket, takes that bucket's lock, and then modifies or walks only that chain. Insertion is O(1); lookup and removal are O(1) on average while the number of entries stays close to the number of buckets.

The helpers in `<linux/hashtable.h>` provide no synchronization, so we create our own structure for a bucket. Each bucket is a small structure holding the chain head (`hlist_head`) together with the spinlock that protects it:

```c
struct evfs_ht_bucket {
    spinlock_t lock;
    struct hlist_head head;
} ____cacheline_aligned_in_smp;
```

We chose per-bucket locks over a single table-wide lock because operations on different temporary inodes are independent. With one lock, every create and
free would serialize; with per-bucket locks, two operations contend only when
their keys hash to the same bucket.

Each bucket is aligned to a cache line on SMP builds. Without this, several buckets would share one line, and a CPU taking one bucket's lock would invalidate that line for CPUs working on neighbouring buckets (false sharing), reintroducing contention between operations that are logically independent. 

The overall tracker structure is defined as:

```c
struct evfs_tino_tracker {
    struct evfs_ht_bucket tbl[1 << TINO_HTBL_BITS];
};
```

##### Life Cycle

1. **Mount:** EVFS creates a hashtable on the superblock info struct and initialize all bucket locks.
2. **Creation:** When a temporary inode is allocated, it is added to the table.
3. **Voluntary free:** When the inode is freed from the `evfs_inode_free`, it is removed from the table. Note that linking an EVFS created inode to a directory entry does NOT remove it from the table unless the `evfs_inode_free` is called after.
4. **Unmount:** `put_super` walks every bucket with `hash_for_each_entry_safe`, removes each remaining entry, and releases the inode. After this pass the table is empty.

##### Function Prototypes

| Function | Behaviour |
| -------- | ------- |
| `int evfs_tino_hold(struct evfs_tino_tracker * tracker, struct inode * ino)` | Insert a newly created temporary inode. Return `-EEXIST` if the specified inode is already added to the table, else 0. |
| `int evfs_tino_release(struct evfs_tino_tracker * tracker, unsigned long inode_num)` | Remove an inode that has been linked or freed. Return `-ENOENT` if the specified inode is not in the table, else 0. |
| `void evfs_tino_tracker_init(struct evfs_tino_tracker * tracker)` | Initialize every bucket at mount. |
| `void evfs_tino_tracker_final(struct evfs_tino_tracker * tracker)` | Release every remaining entry at unmount. |

##### Limitation and planned change

The table never resizes, but the number of live temporary inodes has no upper bound. Average chain length is n / 2^`TINO_HTBL_BITS` for $n$ tracked inodes, so under a workload that creates many temporary inodes, lookups and removals degrade from O(1) toward O(n), and each bucket lock is held for longer.

We therefore plan to move to the kernel's resizable hash table, `<linux/rhashtable.h>`. It grows and shrinks automatically with the number of entries, which keeps chains short at any load. It also supplies its own concurrency control (lock-free lookups under RCU and per-bucket locking for updates), so our separate lock array would be removed.

Because the table is hidden behind the interface above, the change is confined to the implementation of those four functions and to the embedded node type (`hlist_node` becomes `rhash_head`). The one behavioural change is that lookups would run under RCU, so a tracked inode's memory must be freed after an RCU grace period, not immediately.

#### Temporary Block Tracking

source code:
- `fs/evfs/tblk.c`: helper functions that initialize, finalize the global inode. The actual track and untrack functions are implemented in file-system specific EVFS files because each file-system link blocks to an inode differently. 
- `include/linux/evfs.c`: structure definition for the temporary block tracking structure. 

##### Data structure

The tracking structure is the global inode's native mapping. EVFS will allocate an orphan inode if it finds a free inode on mount, then hold a pointer to it with `((struct evfs_tblk_tracker *) (tracker))->global_inode`. Note the global inode is not added to the temporary inode tracker to avoid EVFS users freeing the global inode.

```c
struct evfs_tblk_tracker {
    struct inode * global_inode;
};
```

- **ext4:** the inode's extent tree, keyed by logical block. One allocation
  is one extent.
- **f2fs:** the block-address slots of the inode's node tree (the inode
  block, direct node blocks, and indirect and double-indirect node blocks).
  One allocation of N blocks occupies $N$ consecutive slots.

An allocation is passed between EVFS and the file system as a descriptor:

```c
struct evfs_ext {
    unsigned long long lblk;   /* logical start in the global inode */
    unsigned long long pblk;   /* physical start */
    unsigned long long len;    /* length in blocks */
};
```

The descriptor is only an argument; it is not stored after the call returns. If the call is successful, the user-space program is responsible for recording the virtual address mapped to the given physical address.

##### Function Prototypes
| Function | Behaviour |
| -------- | --------- | 
| `int [FS]_evfs_ext_track(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext)` | Maps specified range into the global inode, and writes the chosen logical start to `ext->lblk`. Returns 0. If any physical address within the range is already tracked, blocks will not be mapped, returns `-EEXISTS` and leaves the descriptor unmodified. |
| `int [FS]_evfs_ext_list(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext, unsigned long len)` | list all the extents that are mapped to the global inode. Writes at most `len` entries into the `ext` array which will be copied to user-space. If user-space didn't allocate enough memory to store sufficient entries, returns `-EFAULT`. This function is for debugging only. |
| `int [FS]_evfs_ext_untrack(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext)` | If the whole range is mapped in the global inode, unmaps it, frees the blocks, and returns 0. If the range is not mapped, or extends past what is mapped, returns `-ENOENT` and changes nothing. |
| `void evfs_tblk_tracker_init(struct evfs_tblk_tracker * tracker)` | Allocate the global inode and holds it to the tracker on mount. If fails, the tracker inode will be a NULL pointer, Subsequent EVFS block operations will not be allowed. |
| `void evfs_tblk_tracker_final(struct evfs_tblk_tracker * tracker)` | Release the global inode. |

Each of the per file system extent tracking mechanism:

- `[FS]_evfs_ext_track(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext)`
- `[FS]_evfs_ext_list(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext, unsigned long len)`
- `[FS]_evfs_ext_untrack(struct evfs_tblk_tracker * tracker, struct evfs_ext * ext)`

should utilize its own file system mechanism to add/list/remove blocks from the global inode. For example, EXT4's implementation utilizes its extent tree and extent helpers and F2FS implementation uses direct indexing for logical block addresses.

##### Lifecycle

1. **Mount:** EVFS creates the global inode as an orphaned inode with no blocks.
2. **Allocate:** `evfs_ext_track` maps the new blocks into the global inode and returns the logical start, which user space keeps as its handle.
3. **Free:** `evfs_ext_untrack` checks the range with the native lookup and unmaps it.
4. **Swap:** The range is checked the same way, then exchanged into the target inode, physical range in global inode will be swapped with the ones in the specified inode.
5. **Unmount:** Release the global inode with `iput(tracker->global_inode)`.


## Generic EVFS

### Function Prototypes

With temporary inode tracking and block tracking, below are the updated function prototypes that needs a change. Function prototypes not listed below remain unchanged.

| Function Prototype | Behaviour |
| ------------------ | ----------- |
| `s64 extent_alloc(u64 addr, u64 len)` | Allocate a specified extent by its physical address range.<br/>First check if global inode is `NULL`, if so, returns `-EFAULT`. If any physical block is used, return `-EEXIST`. If allocation is successful, the range is mapped to the global inode using `[FS]_evfs_ext_track`. The tracking helper should not fail during mapping in any circumstances. Since mapping is blocked after the actual allocation (`test_and_set_bit` in ext4 and multiple lockings in f2fs), one of the CPUs contending allocation will success to proceed and map physical block to logical blocks, while the others will fail before it's able to do so. Return any error as `-ERRNO` from EXT4 helpers directly including `[FS]_evfs_ext_track`. Return logical block address if the entire operation is successful. |
| `s64 extent_free(u64 addr, u64 len)` | Free a specified extent by its virtual address range. First check if global inode is `NULL`, if so, returns `-EFAULT`, if any virtual block is freed, return `-ENOENT`. If the deallocation is successful, the range is removed from the global inode using `[FS]_evfs_ext_track`. The untracking helper should not fail for the same reason that it's blocked by `test_and_set`. Return 0 if the entire operation is successful. |
| `int inode_map(u64 inode_nr, u64 log_blk_target_inode, u64 log_blk_global_inode,u64 len, u64 version)` | Swap a specified range in the global inode. It checks if the range is held by the global inode, and if so acquire necessary locking and check the version. If version is not matched, release locks and return `-EAGAIN`. If version matches, `[FS]_evfs_ext_untrack` specified extent from global inode, swap it with the target inode and `[FS]_evfs_ext_track` any leaked block back the the global inode with a virtual address. Finally returns 0. In case of failures calling helpers return the error code returned by the first failed call. |

