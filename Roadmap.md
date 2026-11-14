# Roadmap

## Testing Infrastructure
- [ ] (low priority) migrate c binaries and bash scripts to Cython + pytest: existing bash scripts are difficult to modularize and reuse, and string manipulation in Bash can be cumbersome and unintuitive.

## Interface Design
- [ ] EVFS Temporary inode and block tracking: helpers
  - [ ] Use `linux/hashtable.h` for inode tracking: pending migration to `linux/rhashtable`
    - [ ] initialization: initialize the hashtable and per-bucket locks at mount
      - [ ] add a hashtable node in VFS inode: should migrate to rhashtable node
      - [ ] add temp inode tracker structure to superblock
        - [x] ext4
        - [ ] f2fs
      - [ ] initialize the tracker on mount
        - [x] ext4
        - [ ] f2fs
    - [x] finalization: release all EVFS orphaned inode at unmount
    - [x] hold: track an inode given a non-NULL pointer to the inode
    - [x] release: untrack an inode given its inode number
  - [ ] block tracking:
    - [ ] initialization: allocate the global inode (requires per FS inode alloc + free inode iteration) at mount
      - [ ] add temp block tracker structure to superblock
        - [x] ext4
        - [ ] f2fs
      - [ ] initialize the tracker on mount
        - [x] ext4
        - [ ] f2fs
    - [x] finalization: release the global inode at unmount
    - [ ] (DEBUG ONLY) list all extents in the global inode
      - [ ] ext4
      - [ ] f2fs
    - [ ] track an extent: add ext4 extent to global inode
      - [ ] ext4
      - [ ] f2fs
    - [ ] untrack an extent: remove ext4 extent to global inode
      - [ ] ext4
      - [ ] f2fs

- [ ] EXT4 EVFS implementation
  - [ ] extent alloc `ext4_evfs_extent_alloc`
    - [x] block allocation `ext4_evfs_block_alloc` (bash script test passed)
    - [x] find a contiguous space to allocate the extent of the required length
  - [ ] extent free `ext4_evfs_extent_free`
    - [x] block free `ext4_evfs_block_free` (bash script test passed)
    - [ ] freeing an extent: extent free is not supported, but we can free contiguous block using block free
  - [x] inode allocation `ext4_evfs_inode_alloc` (bash script test passed)
    - [x] NOTE: block allocation is tested to be working using bash script
  - [x] inode free `ext4_evfs_inode_free` (bash script test passed)
  - [x] dentry add `ext4_evfs_dentry_add`: link an inode to a directory (bash script test passed)
  - [x] dentry delete `ext4_evfs_dentry_delete`: unlink an inode from a directory (bash script test passed)
  - [x] dentry update `ext4_evfs_dentry_update`: atomically swap an inode with the specified inode (bash script test passed)
    - [ ] culprit: cache needs to be invalidated manually using bash script, do we need to invalidate the cache too?
  - [x] dentry read `ext4_evfs_dentry_read`: list all the directory entries of a directory inode (bash script test passed)
  - [x] extent read `ext4_evfs_extent_read`: list all the extents of an inode (bash script test passed)
  - [ ] extent swap `ext4_evfs_extent_map`
    - [x] extent swap (bash script test passed, verifier + reader race condition test passed)
    - [ ] grab blocks from global inode instead of from any used blocks
    - [ ] store blocks back the global inode

- [ ] F2FS EVFS implementation
  - [ ] extent alloc `f2fs_evfs_extent_alloc`
    - [ ] block allocation `f2fs_evfs_block_alloc` (pending, required pinned inode to prevent physical address from drifting)
    - [x] find a contiguous space to allocate the extent of the required length
    - [ ] patch the gc so it recognized the global inode and never tries to unpinned it during foreground GC
  - [ ] extent free `f2fs_evfs_extent_free`
    - [ ] block free `f2fs_evfs_block_free`
    - [ ] freeing an extent: extent free is not supported, but we can free contiguous block using block free
  - [ ] inode allocation `f2fs_evfs_inode_alloc`
  - [ ] inode free `f2fs_evfs_inode_free`
  - [ ] dentry add `f2fs_evfs_dentry_add`: link an inode to a directory
  - [ ] dentry delete `f2fs_evfs_dentry_delete`: unlink an inode from a directory
  - [ ] dentry update `f2fs_evfs_dentry_update`: atomically swap an inode with the specified inode
  - [ ] dentry read `f2fs_evfs_dentry_read`: list all the directory entries of a directory inode
  - [ ] extent read `f2fs_evfs_extent_read`: list all the extents of an inode (bash script test passed)
  - [ ] extent swap `f2fs_evfs_extent_map`
    - [ ] extent swap
    - [ ] grab blocks from global inode instead of from any used blocks
    - [ ] store blocks back the global inode

- [ ] Generic EVFS functions
  - [x] inode read `evfs_inode_read`: stat an inode with `i_version` (bash script test passed)
  - [x] inode get `i_version` `evfs_iver`: read the inode `i_version` (bash script test passed: `ctime/mtime` updated $\implies$ `i_version` changed (the converse is not true))

## Benchmarking
- [ ] TBD

