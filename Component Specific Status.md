<details>
<summary><h2>Testing Infrastructure</h2></summary>

  $\textbf{\color{#3366cc}{M}}$: Test in bash script is ready but needs migration  

  <details>
  <summary><h3>Test Helpers (cffi + pytest)</h3></summary>
  
  - [x] create helpers to mount, unmount and file system tools (debugfs, f2fs-tools)
  - [x] create helpers to restart the script as root, (de-)escalate privileges
  - [x] create build scripts to compile cffi
  
  </details>
  
  <details>
  <summary><h3>EXT4 Test Cases</h3></summary>
  
  - [ ] extent allocation
    - [x] one free block
    - [ ] one used block
    - [ ] extent with all blocks freed
    - [ ] extent with at least one blocks used
  - [ ]  extent free
    - [ ] one free block
    - [ ] $\textbf{\color{#3366cc}{M}}$ one block used by eVFS
    - [ ] one block not used by eVFS
    - [ ] extent with at least one blocks not owned by eVFS
    - [ ] extent with all blocks owned by eVFS
  - [ ] inode allocation
    - [ ] $\textbf{\color{#3366cc}{M}}$ free
    - [ ] used
  - [ ] inode free
    - [ ] free
    - [ ] $\textbf{\color{#3366cc}{M}}$ used by eVFS
    - [ ] not used by eVFS
  - [ ] free block iterate
  - [ ] free inode iterate
  - [ ] $\textbf{\color{#3366cc}{M}}$ direntry add 
  - [ ] $\textbf{\color{#3366cc}{M}}$ direntry delete
  - [ ] $\textbf{\color{#3366cc}{M}}$ direntry read
  - [ ] dentry update
  - [ ] dentry iterate
  - [x] iversion: verify change condition (for optimistic concurrency control in inode map)
    - [x] mtime changed && iversion is queried => iversion changed
  - [ ] inode map (a.k.a extent swap)
    - [ ] swap extents with 1 extent in target
    - [ ] $\textbf{\color{#3366cc}{M}}$ swap extents that spans 2 inclusive separate extents in target
    - [ ] swap extents that spans the entire range of 2 separate extents in target
    - [ ] atomicity with unchanged iversion: swap an extent in a file while verifying if content changes (needs migration)
    - [ ] atomicity with changed iversion: shoud fail
    - [ ] $\textbf{\color{#3366cc}{M}}$ concurrency: 2 swappers should be sequentialized
  
  </details>
  <details>
  <summary><h3>F2FS Test Cases</h3></summary>
  
  - [ ] extent allocation
    - [ ] one free block
    - [ ] one used block
    - [ ] extent with all blocks freed
    - [ ] extent with at least one blocks used
  - [ ]  extent free
    - [ ] one free block
    - [ ] one block used by eVFS
    - [ ] one block not used by eVFS
    - [ ] extent with at least one blocks not owned by eVFS
    - [ ] extent with all blocks owned by eVFS
  - [ ] inode allocation
    - [x] free
    - [ ] used
  - [ ] inode free
    - [ ] free
    - [ ] used by eVFS
    - [ ] not used by eVFS
  - [ ] free block iterate
  - [ ] free inode iterate
  - [ ] direntry add 
  - [ ] direntry delete
  - [ ] direntry read
  - [ ] dentry update
  - [ ] dentry iterate
  - [ ] inode map (a.k.a extent swap): use ctime instead of mtime (since mtime can be reverted from userspace; iversion is not available in f2fs)
    - [ ] swap extents with 1 extent in target
    - [ ] swap extents that spans 2 inclusive separate extents in target
    - [ ] swap extents that spans the entire range of 2 separate extents in target
    - [ ] atomicity with unchanged iversion: swap an extent in a file while verifying if content changes (needs migration)
    - [ ] atomicity with changed iversion: shoud fail
    - [ ] concurrency: 2 swappers should be sequentialize
  
  </details>
</details>

---

<details>
  <summary><h2>Temporary Inode and Block Tracking</h2></summary>
  <details>
  <summary><h3>Inode Tracking</h3></summary>
  
  - [x] initialization: initialize the hashtable and per-bucket locks at mount
    - [x] add a hashtable node in VFS inode
    - [x] add temp inode tracker structure to superblock
      - [x] ext4
      - [x] f2fs
    - [x] initialize the tracker on mount
      - [x] ext4
      - [x] f2fs
  - [x] finalization: release all eVFS orphaned inode at unmount
  - [x] hold: track an inode given a non-NULL pointer to the inode
  - [x] release: untrack an inode given its inode number
  
  </details>
  <details>
  <summary><h3>Block Tracking</h3></summary>
  
  - [x] initialization: allocate the global inode (requires per FS inode alloc + free inode iteration) at mount
    - [x] add temp block tracker structure to superblock
      - [x] ext4
      - [x] f2fs
    - [x] initialize the tracker on mount
      - [x] ext4
      - [x] f2fs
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
  
  </details>
</details>

---

<details open>
<summary><h2>EXT4 eVFS implementation</h2></summary>

- [x] iversion read `ext4_evfs_iver`
- [ ] extent alloc `ext4_evfs_extent_alloc`
  - [ ] block allocation `ext4_evfs_block_alloc` <text color="red">need to reject bigalloc mode</text>
  - [x] find a contiguous space to allocate the extent of the required length
- [ ] extent free `ext4_evfs_extent_free`
  - [x] block free `ext4_evfs_block_free`
  - [ ] freeing an extent: extent free is not supported, but we can free contiguous block using block free
- [ ] free block iteration `ext4_evfs_fspace_iter`: need to use this helper `find_inode_bit`
- [x] inode allocation `ext4_evfs_inode_alloc`
- [x] inode free `ext4_evfs_inode_free`
- [x] dentry add `ext4_evfs_dentry_add`: link an inode to a directory
- [x] dentry delete `ext4_evfs_dentry_delete`: unlink an inode from a directory
- [ ] dentry update `ext4_evfs_dentry_update`: atomically swap an inode with the specified inode
  - [ ] NOTE: this function needs a rewrite: need to modify the page cache (bring it in if dentry not cached), and let ext4 write backs. Current implementation 1. only reads block 0 of a dir inode and so iterating over dentries can miss target; 2. doesn't check if the name already exists in the directory entries; 3. risks a race condition by by-passing page cache.
- [x] dentry read `ext4_evfs_dentry_read`: list all the directory entries of a directory inode
- [ ] dentry iterate `ext4_evfs_dentry_iterate`
- [x] extent read `ext4_evfs_extent_read`: list all the extents of an inode
- [ ] extent swap `ext4_evfs_extent_map`
  - [x] swap extent given by user (needs migration to using the global inode)
  - [ ] grab blocks from global inode instead of from any used blocks
  - [ ] store blocks back in the global inode

</details>

---

<details open>
<summary><h2>F2FS eVFS implementation</h2></summary>

- [ ] extent alloc `f2fs_evfs_extent_alloc`
  - [ ] block allocation (WIP)
  - [x] find a contiguous space to allocate the extent of the required length
  - [ ] patch the gc so it recognized the global inode and never tries to unpinned it during foreground GC
- [ ] extent free `f2fs_evfs_extent_free`
- [ ] free block iteration `f2fs_evfs_fspace_iter`
- [x] inode allocation `f2fs_evfs_inode_alloc`
- [ ] inode free `f2fs_evfs_inode_free` (WIP)
- [ ] dentry add `f2fs_evfs_dentry_add`: link an inode to a directory
- [ ] dentry delete `f2fs_evfs_dentry_delete`: unlink an inode from a directory
- [ ] dentry read `f2fs_evfs_dentry_read`: list all the directory entries of a directory inode
- [ ] dentry update `f2fs_evfs_dentry_update`: atomically swap an inode with the specified inode
- [ ] dentry iterate `f2fs_evfs_dentry_iterate`
- [ ] extent read `f2fs_evfs_extent_read`: list all the extents of an inode
- [ ] extent swap `f2fs_evfs_extent_map`
  - [ ] swap extent given by user
  - [ ] grab blocks from global inode instead of from any used blocks
  - [ ] store blocks back the global inode

</details>

---

<details>
<summary><h2>Generic eVFS functions</h2></summary>

- [x] ~read inode~: use stat to read inode metadata

</details> 

