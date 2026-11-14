## Implementation

With temporary inode tracking and block tracking, below are the the updated function prototypes that needs a change. Function prototypes not listed below remain unchanged.

---

```c
s32 extent_alloc(u64 paddr, u64 len, u64 * laddr)
```
Allocate the specified physical address range.

A successful call to this function returns 0, and laddr will be set to the logical block start address mapped to the physical block address start.

If global inode fails to be initialized (i.e. its value is `NULL`), this operation fails with `-EFAULT`.

If a physical block is already marled as used, this operation fails with `-EEXISTS`.

If allocation is successful, it will map the allocated physical block with a possible logical address range. This may fail if the all logical addresses in gloabl inode are used. But mapping should not fail with `-EEXISTS` because it's blocked after the actual allocation (e.g. `test_and_set_bit` in ext4).

If a journal operation or any help function fails, its error will be passed on.

---

```c
s32 extent_free(u64 laddr, u64 len, u64 * paddr)
```
Free the specified physical address range.

A successful call to this function returns 0, and laddr will be set to the logical block start address mapped to the physical block address start.

---

```c
int inode_map(u64 inode_nr, u64 lblk_target, u64 lblk_global, u64 len, u64 exp_version)
```
Swap physical block address range in the global inode.

A successful call to this function returns 0.

If the logical range is not used by the global inode, this operation fails with `-EEXISTS`.

If `i_version != exp_version`, the inode's data is changed, and the operation fails with `-EAGAIN`.

It will use `FS_evfs_ext_untrack` to remove the blocks from the global inode before swapping the physical address into the target inode, and use `FS_evfs_ext_track` to insert the blocks with which the swap replaces, to the global inode.

If a journal operation or any helper function fails, its error will be passed on.

\* `FS_evfs_ext_untrack` and `FS_evfs_ext_track` are functions implemented in each file system's eVFS interface. Their information can be found here [[Temporary Block and Inode Tracking]].

