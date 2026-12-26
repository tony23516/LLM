# LLM
Testing Storage Health

1. Memtest86 verified ram stability (takes hrs)
Ran on disk 2, created extra partitions (separated from 4TB D: to 256MB D:, 512MB F: and 3.7TB unallocated)
Cleaning:
  use windows disk management to verify the partitions
  right click each partition to delete
  use admin powershell --> diskpart
  in diskpart select the drive then clean and reformat

2. Test memory health on crystaldiskinfo

3. Test memory capacity and stability on h2testw
Can run multiple instances to check multiple disks at once (takes hrs for each)
