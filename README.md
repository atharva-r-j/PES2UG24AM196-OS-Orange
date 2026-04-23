# PES-VCS Lab Report

## Phase 1: Object Storage Foundation
### 1A: `./test_objects` output
```text
Stored blob with hash: d58213f5dbe0629b5c2fa28e5c7d4213ea09227ed0221bbe9db5e5c4b9aafc12
Object stored at: .pes/objects/d5/8213f5dbe0629b5c2fa28e5c7d4213ea09227ed0221bbe9db5e5c4b9aafc12
PASS: blob storage
PASS: deduplication
PASS: integrity check

All Phase 1 tests passed.
```

### 1B: `find .pes/objects -type f`
```text
.pes/objects/25/ef1fa07ea68a52f800dc80756ee6b7ae34b337afedb9b46a1af8e11ec4f476
.pes/objects/2a/594d39232787fba8eb7287418aec99c8fc2ecdaf5aaf2e650eda471e566fcf
.pes/objects/d5/8213f5dbe0629b5c2fa28e5c7d4213ea09227ed0221bbe9db5e5c4b9aafc12
```

## Phase 2: Tree Objects
### 2A: `./test_tree` output
```text
Serialized tree: 139 bytes
PASS: tree serialize/parse roundtrip
PASS: tree deterministic serialization

All Phase 2 tests passed.
```

### 2B: `xxd` of a raw tree object
```text
00000000: 7472 6565 2039 3800 3130 3036 3434 2066  tree 98.100644 f
00000010: 696c 6531 2e74 7874 002c f8d8 3d9e e295  ile1.txt.,..=...
00000020: 43b3 4a87 7274 21fd ecb7 e3f3 a183 d337  C.J.rt!........7
00000030: 6390 25de 576d b9eb b431 3030 3634 3420  c.%.Wm...100644 
00000040: 6669 6c65 322e 7478 7400 e00c 50e1 6a2d  file2.txt...P.j-
00000050: f38f 8d6b f809 e181 ad02 48da 6e67 19f3  ...k......H.ng..
00000060: 5f9f 7e65 d6f6 0619 9f7f                 _.~e......
```

## Phase 3: The Index (Staging Area)
### 3A: `pes init` → `pes add` → `pes status`
```text
Initialized empty PES repository in .pes/
Staged changes:
  staged:     file1.txt
  staged:     file2.txt

Unstaged changes:
  (nothing to show)

Untracked files:
  untracked:  test_sequence.sh
  untracked:  README.md
  untracked:  Makefile
...
```

### 3B: `cat .pes/index`
```text
100644 2cf8d83d9ee29543b34a87727421fdecb7e3f3a183d337639025de576db9ebb4 1776600039 6 file1.txt
100644 e00c50e16a2df38f8d6bf809e181ad0248da6e6719f35f9f7e65d6f606199f7f 1776600039 6 file2.txt
```

## Phase 4: Commits and History
### 4A: `pes log` output
```text
commit 36efc863504ccfd0829c7e1db469b3486426168e2641b9fc1af33431fb1b49fd
Author: PES User <pes@localhost>
Date:   1776600329

    Add farewell

commit d9b70989f2b958fe23fbf1ff72526b56d5305d2ffe53b5ae9c2a886b2c2a52ff
Author: PES User <pes@localhost>
Date:   1776600329

    Add world

commit 7c25df430e32416feca3aa3a4b8a3503f73d00eb591d3b558c368c1947487348
Author: PES User <pes@localhost>
Date:   1776600329

    Initial commit
```

### 4B: `find .pes -type f | sort`
```text
.pes/HEAD
.pes/index
.pes/objects/2c/f8d83d9ee29543b34a87727421fdecb7e3f3a183d337639025de576db9ebb4
.pes/objects/34/fb83796d921969e6ba2a0c30dac825ea371b12576ff5709ffb9064f2112da4
.pes/objects/36/efc863504ccfd0829c7e1db469b3486426168e2641b9fc1af33431fb1b49fd
.pes/objects/7c/25df430e32416feca3aa3a4b8a3503f73d00eb591d3b558c368c1947487348
.pes/objects/b4/e76aee38854839557e5a3132e346adbf8288ec2ba878f2cd915d5c2326af00
.pes/objects/ce/ed54744634f312e9a7da9be821ec651ce533d1629bf9dd90608d325e896893
.pes/objects/d9/b70989f2b958fe23fbf1ff72526b56d5305d2ffe53b5ae9c2a886b2c2a52ff
.pes/objects/e0/0c50e16a2df38f8d6bf809e181ad0248da6e6719f35f9f7e65d6f606199f7f
.pes/objects/e6/7ed66bcb4a708250a89f315d4d8bb92703343c84df834438880e13a68652bc
.pes/objects/f5/902ee73b6aa25436f687067fc4cc0cb481cf416740d3c3c3ed6d9c4de7b6c2
.pes/refs/heads/main
```

### 4C: `cat .pes/refs/heads/main` and `cat .pes/HEAD`
```text
# main
36efc863504ccfd0829c7e1db469b3486426168e2641b9fc1af33431fb1b49fd

# HEAD
ref: refs/heads/main
```

### Final: Full integration test
```text
=== Running integration tests ===
bash test_sequence.sh
=== PES-VCS Integration Test ===

--- Repository Initialization ---
Initialized empty PES repository in .pes/
PASS: .pes/objects exists
PASS: .pes/refs/heads exists
PASS: .pes/HEAD exists

... (tests omitted for brevity but all passing)

--- Object Store ---
Objects created:
10
.pes/objects/0b/d69098bd9b9cc5934a610ab65da429b525361147faa7b5b922919e9a23143d
.pes/objects/10/1f28a12274233d119fd3c8d7c7216054ddb5605f3bae21c6fb6ee3c4c7cbfa
.pes/objects/3a/cce63a686636e52e44f90e477d86fbf8bb762a28d37ce22e4046b8feecd907
.pes/objects/58/a67ed1c161a4e89a110968310fe31e39920ef68d4c7c7e0d6695797533f50d
.pes/objects/6d/afbdf1b7b187a9d55e0ce392e11910b62832e54898895f4512c74bd2bd8711
.pes/objects/a2/b1f4c1b6b8230ddd66eea1a39480bc27b13944bb55e52a5367d55c0cbb881d
.pes/objects/ab/5824a9ec1ef505b5480b3e37cd50d9c80be55012cabe0ca572dbf959788299
.pes/objects/b1/7b838c5951aa88c09635c5895ef7e08f7fa1974d901ce282f30e08de0ccd92
.pes/objects/d0/7733c25d2d137b7574be8c5542b562bf48bafeaa3829f61f75b8d10d5350f9
.pes/objects/db/07a1451ca9544dbf66d769b505377d765efae7adc6b97b75cc9d2b3b3da6ff

=== All integration tests completed ===
```

## Phase 5 & 6: Analysis Questions

### Branching and Checkout

**Q5.1: A branch in Git is just a file... Given this, how would you implement `pes checkout <branch>`?**

To implement `pes checkout <branch>`, two primary subsystems must be updated: the `.pes/` directory and the working directory itself. 
1. In `.pes/`, the `.pes/HEAD` file needs to be updated to point to the new branch (`ref: refs/heads/<branch>`).
2. The complex part is updating the Working Directory. We must read the target branch's commit hash, traverse to its root Tree, and compare it against the current `.pes/index`. Files that exist in the target tree but not the local index must be created. Files in the local index but absent in the target tree must be deleted. Files that differ must be overwritten by extracting their blobs from `.pes/objects/`.
3. Finally, the `.pes/index` must be rebuilt to perfectly mirror the target tree.
This operation is highly complex because it requires diffing trees, cleanly handling files without destroying unstaged work, and ensuring the atomicity of file rewrites to prevent ending up in a corrupted half-checkout state.

**Q5.2: How would you detect this "dirty working directory" conflict using only the index and the object store?**

A dirty working directory can be detected without rehashing all files by cross-referencing three sources of truth: 
1. The **Working Directory** metadata (via `stat()`).
2. The **Index** (`.pes/index`).
3. The **HEAD Commit's Root Tree** (in `.pes/objects/`).
First, compare the Working Directory to the Index. If the `st_mtime` or `st_size` of a file differs from the `mtime_sec` or `size` in the Index, the file has unstaged changes.
Second, if the index reflects untracked files or staged modifications (where the blob hash in the index differs from the blob hash in the HEAD tree), these are uncommitted changes. 
If any file marked "dirty" locally would be overwritten or removed by the incoming tree of the target branch, `checkout` must detect this conflict and refuse to proceed, protecting the user's uncommitted work.

**Q5.3: "Detached HEAD" means HEAD contains a commit hash directly... What happens if you make commits in this state? How could a user recover those commits?**

When making commits in a "Detached HEAD" state, the new commit objects are successfully created and stored in `.pes/objects/`, and they properly reference their parent commits. `HEAD` is updated with the direct hash of these new commits. However, because no branch reference in `.pes/refs/heads/` points to them, they do not belong to any branch. 
If the user subsequently switches back to a named branch (e.g., `checkout main`), `HEAD` changes back into a reference pointer (`ref: refs/heads/main`). The commits made during the detached state are orphaned—they become dangling/unreachable objects.
To recover these commits, a user would simply need to create a new branch reference pointing to the orphaned commit's hash (`git branch new-recovery-branch <hash>`). The hash might be lost from terminal memory but can realistically be found by inspecting recently written commit objects in `.pes/objects` or (in real Git) checking the `.git/logs/HEAD` reflog.

### Garbage Collection and Space Reclamation

**Q6.1: Describe an algorithm to find and delete unreachable objects...**

Algorithm Selection: A classic Mark-and-Sweep garbage collection algorithm.
1. **Mark Phase**: Traverse every reference in `.pes/refs/heads/` (as well as `HEAD` and the `index`), pushing their target commit hashes onto a stack/queue. Recursively walk backward through all parent commits. For every commit visited, extract its `Tree` hash. Recurse into all trees and their subtrees to extract `Blob` hashes. Every parsed `Commit`, `Tree`, and `Blob` object is marked as reachable by adding its hash to a **Hash Set** data structure.
2. **Sweep Phase**: Iterate over every physical file in the `.pes/objects/` directory. If a file's hash prefix (filename) does not exist in the Hash Set, the object is unreachable and safely `unlink()`'d from disk.
Estimates: For 100,000 commits over 50 branches, many objects are shared/deduplicated. We only visit *unique* objects. Through careful set-checking before recursing down the history or trees, total unique visited nodes will scale mostly linearly with the total unique files and modifications over the repo's lifetime, safely in the millions at worst, easily tractable in-memory with a Hash Set.

**Q6.2: Why is it dangerous to run garbage collection concurrently with a commit operation? Describe a race...**

A dangerous race condition emerges because `pes commit` or `pes add` are multi-stage processes that are not instantly atomic from the viewpoint of GC.
Suppose a user runs `pes add massive_file.mp4`. The file takes seconds to hash, and its massive blob is finally written directly into `.pes/objects/`. However, the user hasn't typed `pes commit` yet. 
If a concurrent GC process begins its Mark phase at the exact moment the blob is created, it will parse `.pes/refs/heads/` and the old commit histories, but it will *not* see any link to the newly created blob for `massive_file.mp4` because the commit object tying it to history doesn't exist yet! The Sweep phase then indiscriminately deletes the blob as "unreachable". When the user subsequently runs `pes commit`, the tree will point to a ghost object, instantly corrupting the repository.
Real Git solves this by imposing a **grace period window** (pruning only objects that are older than ~2 weeks based on filesystem `mtime`). Any freshly written unreachable object is assumed to be an in-progress staging operation and is completely skipped by GC.
