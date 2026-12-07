# DFI102 Practical Lab: USB Disk Image Acquisition and Hash Verification

**Course:** DFI102, Introduction to Computer and Digital Forensics (ICDFA)
**Author:** Thobile Ngcobo ([@ThobileSudo](https://github.com/ThobileSudo))
**Date:** 7 December 2026

In this lab I acquired a full bit-for-bit forensic image of a USB flash drive, calculated the SHA-256 hash of the whole source drive and of the image, and compared them. My first attempt did not match, so I investigated, fixed my method, and repeated the acquisition with the USB set to read-only. The final hashes match.

**Full report with screenshots:** [DFI102_USB_Disk_Image_Acquisition_Report_Thobile_Ngcobo.pdf](DFI102_USB_Disk_Image_Acquisition_Report_Thobile_Ngcobo.pdf)

## Result

| Item | Value |
|---|---|
| Source drive | SanDisk Cruzer Blade USB, serial `03024805012525023749`, `\\.\PHYSICALDRIVE2` |
| Size | 15,682,240,512 bytes (30,629,376 sectors of 512 bytes) |
| Image | `Acquired image2.001`, raw (dd), single file, 15,682,240,512 bytes |
| Source SHA-256 | `47c8469d2b6e182adab7e6278ad64a415a6a9149da1f44a9e56d9057ff23a62d` |
| Image SHA-256 | `47c8469d2b6e182adab7e6278ad64a415a6a9149da1f44a9e56d9057ff23a62d` |
| **Result** | **Hashes match** |

The image also contains the lab's identifying file, `thobile_ngcobo.txt`, which I confirmed by opening the image read-only in FTK Imager.

## What I did

1. Created `thobile_ngcobo.txt` and saved it to the USB drive.
2. Used **Windows 10** with **FTK Imager 8.3.1.6**.
3. Identified the physical USB with `Get-Disk` and `Get-CimInstance Win32_DiskDrive`, and imaged the whole physical drive (not only the E: volume) to a different storage device (D:).
4. Calculated the SHA-256 of the entire source USB and of the image with PowerShell, and compared them.
5. Documented the first mismatch and how I investigated it.
6. Opened the image read-only in FTK Imager and confirmed it contains my file.

## The hash discrepancy

My first attempt did not match. In summary:

- **My hashing method was wrong.** Windows reports the drive size as 15,677,383,680 bytes, rounded down to a whole cylinder, but the drive really has 30,629,376 sectors (15,682,240,512 bytes). My first source hash stopped about 4.6 MB early, so that comparison was not valid. Hashing the full drive with the corrected size gave `47c8469d...23a62d`.
- **The first image still differed.** The first image's hash (`2921e351...08c902`) differs from the source hash, although FTK had verified it against the drive (MD5 and SHA-1 match) when it was created. The most likely explanation is that the USB was mounted and writable, so Windows changed it after the first acquisition. I did not prove this, because FTK does not calculate SHA-256 and I did not hash the drive before the first image.
- **A second image was only half the drive size** (8,388,608,000 bytes), so I did not use it.
- **Fix:** I set the USB to read-only with `diskpart`, acquired the full drive again, and hashed exactly as many bytes as the image contains. The hashes matched.

The full investigation, with screenshots, is in Task Five of the report.

## Method: hashing the raw source drive

`Get-FileHash` failed on the raw drive with "The drive cannot find the sector requested", so I used a script that reads exactly as many bytes as the image file contains. Run it in an Administrator PowerShell, with the USB set to read-only. Check the drive number first.

```powershell
$img = Get-Item "D:\Cases\Forensics\Acquired image2.001"
[long]$remaining = $img.Length
$fs  = [System.IO.File]::Open("\\.\PhysicalDrive2",'Open','Read','ReadWrite')
$sha = [System.Security.Cryptography.SHA256]::Create()
$buf = New-Object byte[] (1MB)
while ($remaining -gt 0) {
  [int]$want = [Math]::Min([long]$buf.Length, $remaining)
  $n = $fs.Read($buf, 0, $want)
  if ($n -le 0) { break }
  $sha.TransformBlock($buf, 0, $n, $null, 0) | Out-Null
  $remaining -= $n
}
$sha.TransformFinalBlock($buf, 0, 0) | Out-Null
($sha.Hash | ForEach-Object { $_.ToString("x2") }) -join ""
$fs.Dispose()
"Bytes left unread: $remaining"   # should be 0
```

Then hash the image and compare:

```powershell
Get-FileHash "D:\Cases\Forensics\Acquired image2.001" -Algorithm SHA256
```

To write-protect the drive before imaging (check the disk number with `list disk` first):

```
diskpart
list disk
select disk 2
attributes disk set readonly
detail disk          # should show Read-only: Yes
```

## Tools

- FTK Imager 8.3.1.6 (acquisition and read-only inspection)
- Windows PowerShell (`Get-FileHash`, `Get-Disk`, `Get-CimInstance`, and the .NET SHA-256 class)
- diskpart (disk read-only attribute)

## Limitations

- No hardware write-blocker was used. The USB was write-protected in software only, and only for the final acquisition.
- FTK Imager calculated MD5 and SHA-1 but not SHA-256, so SHA-256 was calculated separately in PowerShell.
- The disk image itself (about 15.7 GB) is not included in this repository because of its size. The hashes above allow verification.

## Repository contents

- `README.md`: this file
- `DFI102_USB_Disk_Image_Acquisition_Report_Thobile_Ngcobo.pdf`: the full lab report with screenshots
