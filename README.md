# Digital Forensics Lab: Evidence Search and File Metadata

**Analyst:** Wendell Twumasi  
**Date:** December 17, 2026  
**Environment:** Kali Linux (`wendell@kali`), working directory `~/searchLab`, read-only mount point `~/searchLab/usb_ro`  
**Target Disk Image:** `NTFS.001`  
**File Size:** `262694912` bytes  
**MD5 Hash:** `fa7eecd50a691ab3245653ae91b762b2`  
**Full Report:** [Wendell_Twumasi_Evidence_Search_File_Metadata_Report.pdf](report/Wendell_Twumasi_Evidence_Search_File_Metadata_Report.pdf)

---

## Objective & Forensic Methodology

This lab examines a forensic USB disk image (`NTFS.001`) using read-only forensic practices in Linux:
- Locate target files with `find` across name, file type, regular expression, permission, size, and timestamp criteria.
- Inspect file metadata and timestamps (`Access`, `Modify`, `Change`, and `Birth`) with `stat`.
- Conduct controlled timestamp experiments on a writable local file (`myTestFile.txt`) to observe how creation, content modification, permission changes, and reads affect MACB timestamps.

To preserve evidence integrity, `NTFS.001` was attached as a read-only loop device (`losetup --partscan --find --show --read-only`) and mounted read-only (`sudo mount -r`) at `~/searchLab/usb_ro`. All write tests were performed strictly inside the local working directory `~/searchLab`.

---

## 1. Image Acquisition, Read-Only Mount & Directory Structure

```bash
mkdir -p ~/searchLab && cd ~/searchLab
wget -q [https://www.dropbox.com/s/a0lhsmzen68wk1i/NTFS.001](https://www.dropbox.com/s/a0lhsmzen68wk1i/NTFS.001)
ls -l NTFS.001
md5sum NTFS.001
file NTFS.001
sudo losetup --partscan --find --show --read-only NTFS.001
lsblk /dev/loop0
mkdir -p ~/searchLab/usb_ro
sudo mount -r /dev/loop0p1 ~/searchLab/usb_ro
tree ~/searchLab/usb_ro

