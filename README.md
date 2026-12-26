> **Prefer a step-by-step multi-page manual?** Browse the **[Canon LiDE 25 Setup Wiki](../../wiki)** for a tabbed walkthrough.

# Canon CanoScan LiDE 25 on Windows 11 (64-Bit) — Complete Setup & NAPS2 Guide

[![Windows 11](https://img.shields.io/badge/OS-Windows%2011%20(x64)-0078D6?logo=windows11&logoColor=white)](#)
[![Scanner](https://img.shields.io/badge/Hardware-Canon%20CanoScan%20LiDE%2025-CC0000)](#)
[![Software](https://img.shields.io/badge/Software-NAPS2%20(Free%20%26%20Open%20Source)-0D9488)](https://www.naps2.com/)

A tested, step-by-step guide to getting the legacy **Canon CanoScan LiDE 25** (and similar 2005–2008 LiDE models) working on **Windows 11 (64-bit)** for free—including **Canon's original ScanGear preview-and-crop window**, **searchable OCR PDFs**, and **file size compression**.

> **Why this guide exists:** Canon retired official driver updates for the LiDE 25 after Windows 7, and Windows 11's built-in *Windows Fax and Scan* app fails with `"No scanners were detected"` because it ignores legacy TWAIN drivers. This guide solves both issues without paid third-party software.

---
![Canon CanoScan LiDE 25 working on Windows 11 25H2 with NAPS2 and Device Manager](canoscan-lide-25-windows-11-naps2-working.png)

---

## Table of Contents
1. [Official Download Links](#1-official-download-links)
2. [Step-by-Step Windows 11 Driver Installation](#2-step-by-step-windows-11-driver-installation)
3. [Configure NAPS2 & Restore Canon's Preview/Crop Window](#3-configure-naps2--restore-canons-previewcrop-window)
4. [Best ScanGear Settings by Document Type](#4-best-scangear-settings-by-document-type)
5. [Set Up Separate Profiles (Text/OCR vs. High-Res Photos)](#5-set-up-separate-profiles-textocr-vs-high-res-photos)
6. [Compress Already-Scanned PDFs in NAPS2](#6-compress-already-scanned-pdfs-in-naps2)
7. [Bonus NAPS2 Productivity Tweaks](#7-bonus-naps2-productivity-tweaks)

---

## 1. Official Download Links

> **Note:** Driver installers are linked directly from Canon's official support portal rather than hosted in this repository.

| Software | Purpose | Official Download Link |
| :--- | :--- | :--- |
| **Canon LiDE 25 Driver** (`lide25vst6411011aen.exe`) | Legacy Windows 7 (x64) TWAIN & ScanGear CS driver (Ver. 11.0.1.1a) | [Canon Support – LiDE 25 Driver](https://in.canon/en/support/0900319104) |
| **NAPS2** (*Not Another PDF Scanner 2*) | Free, open-source scanning app with TWAIN, Native UI, & Tesseract OCR | [NAPS2 Official Download](https://www.naps2.com/download) |
| **7-Zip** *(Optional)* | Needed to perform the two-step `.exe` extraction | [7-Zip Official Download](https://www.7-zip.org/) |

---

## 2. Step-by-Step Windows 11 Driver Installation

### Phase A: Two-Step Extraction of the Canon Driver
Do **not** double-click the downloaded `.exe` directly, as Windows 11 often blocks the legacy setup wizard.

1. **Unplug the scanner** from your Windows 11 PC before starting.
2. Download `lide25vst6411011aen.exe` from [Canon Support](https://in.canon/en/support/0900319104).
3. **First Extraction:** Right-click `lide25vst6411011aen.exe` and extract it into a folder using **7-Zip** or **WinRAR**. Inside that folder, you will find two files:
   - `SetupSG.exe`
   - `README.TXT`
4. **Second Extraction (Crucial Step):** Right-click `SetupSG.exe` and extract it again into its own subfolder (e.g., `SetupSG\`). This inner folder contains the actual driver files—including **`CNQL25.INF`**—required by Windows 11.

### Phase B: Install via Device Manager
1. Flip the LiDE 25 upside down and verify the physical **lock switch** on the bottom is in the **unlocked** position.
2. Plug the scanner directly into a USB port on your PC (avoid unpowered USB hubs).
3. Press **`Win + X`** and open **Device Manager**.
4. Look under **Other devices** or **Imaging devices** for **CanoScan LiDE 25** (often marked with a yellow warning icon).
5. Right-click **CanoScan LiDE 25** → **Update driver** → **Browse my computer for drivers**.
6. Click **Browse**, select the **inner folder extracted from `SetupSG.exe`**, check **Include subfolders**, and click **Next**.
   - *(Alternative: Open that inner folder, right-click `CNQL25.INF`, and click **Install**.)*

### Phase C: Fix the Windows TWAIN Environment Path
To prevent TWAIN communication errors when scanning:

1. Press the **Windows Key**, type `Environment Variables`, and select **Edit the system environment variables**.
2. Click **Environment Variables...** at the bottom right.
3. Under **System variables**, select **`Path`** and click **Edit...**.
4. Click **New**, paste the exact path below, click **OK** on all windows, and **restart your PC**:
   ```text
   C:\Windows\twain_32\CNQL25
   ```

---

## 3. Configure NAPS2 & Restore Canon's Preview/Crop Window

Because Windows 11's built-in *Windows Fax and Scan* only detects newer WIA drivers, use **NAPS2** to connect directly to Canon's TWAIN driver:

1. Download and install **NAPS2** from [naps2.com/download](https://www.naps2.com/download).
2. Open NAPS2 and click **Profiles** → **New**.
3. Under **Driver**, select **TWAIN Driver**.
4. Click **Choose device**, select **CanoScan LiDE 25**, and click **OK**.
5. Check the box labeled **`Use native UI`** right below the device selection, then click **OK**.
6. Click **Scan** on the main toolbar. Canon's classic **ScanGear CS** window will open, letting you run a fast **Preview** pass, drag the selection frame to crop out white borders, and run a high-resolution final **Scan**.

---

## 4. Best ScanGear Settings by Document Type

When Canon's **ScanGear CS** window opens, match **Color Mode** and **Output Resolution** to your document type:

| Document Type | Color Mode | Resolution | Why It Works Best |
| :--- | :--- | :--- | :--- |
| **Standard Text / Bills / Contracts** | Grayscale | **300 DPI** | Crisp characters for accurate OCR without bloated color data. |
| **Small Print / Faint Receipts** | Grayscale | **400 DPI** | Captures fine serifs and faded thermal ink for clean OCR. |
| **Clean Black & White Forms** | Black and White | **300 DPI** | Produces the smallest possible files (often under 100 KB/page). |
| **Color Documents / IDs / Certificates** | Color | **200–300 DPI** | Preserves stamps, signatures, and photo details without huge files. |
| **Photographs (Archiving / Printing)** | Color | **600 DPI** | High detail for photos; avoid 600 DPI for multi-page text PDFs. |

> **Tip:** Scanning text at 600 DPI slows down the LiDE 25 carriage significantly and increases file size 4x with almost no OCR accuracy gain. Always crop tightly in ScanGear's **Preview** window to eliminate wasted white space.

---

## 5. Set Up Separate Profiles (Text/OCR vs. High-Res Photos)

Create two profiles in NAPS2 (**Profiles → New** / **Copy**) so you never have to tweak compression sliders between scans:

| Setting | Profile 1: `LiDE 25 - Text & OCR` | Profile 2: `LiDE 25 - High-Res Photos` |
| :--- | :--- | :--- |
| **Driver & Device** | `TWAIN Driver` → `CanoScan LiDE 25` | `TWAIN Driver` → `CanoScan LiDE 25` |
| **Use Native UI** | Checked | Checked |
| **Advanced → Image Quality** | Uncheck *Maximum quality*; set slider to **`75`** | Check *Maximum quality (large files)* or set **`95–100`** |
| **Recommended ScanGear Mode** | Grayscale @ 300 DPI (or B&W @ 300 DPI) | Color @ 600 DPI |
| **OCR Behavior** | Enabled (*Run OCR automatically after scanning*) | Disabled |
| **Export Format** | **Save PDF** (Searchable multi-page PDF) | **Save Images** (JPEG or lossless PNG/TIFF) |

Switch between profiles anytime using the **dropdown arrow next to the Scan button**.

---

## 6. Compress Already-Scanned PDFs in NAPS2

You can shrink oversized existing PDFs directly in NAPS2 without rescanning:

1. Open NAPS2 and click **Import** (or drag and drop your existing PDF into the window).
2. Press **`Ctrl + A`** to select all pages, then choose one of the following:
   - **Color / Grayscale PDFs:** Click **Image → Compress**, lower **Max DPI** to `150` or `200`, set **Quality** to `65–75`, and click **OK**.
   - **Plain Black & White Text:** Click **Image → Black & White**, adjust the threshold slider for sharp text, and click **OK**. Before saving, click the **dropdown arrow next to Save PDF → PDF Settings** and check **Allow JBIG2 compression**.
3. Click **Save PDF** and save under a new filename (e.g., `Document_Compressed.pdf`).

---

## 7. Bonus NAPS2 Productivity Tweaks

- **Searchable OCR PDFs:** Click **OCR** on the top toolbar → check **Make PDFs searchable using OCR** → click **Get more languages** to download English (or additional languages) → set **OCR Mode** to **Best**.
- **Timed Batch Scanning:** Use **Batch Scan** with a 5–8 second delay to scan multi-page documents on the flatbed without clicking *Scan* on your PC for each page.
- **Dynamic Filenames:** Under **Save PDF → PDF Settings**, use placeholders like `Scan_$(YYYY)-$(MM)-$(DD)_$(nnn)` for automatic date-stamped filenames.
- **Auto-Deskew:** Select crooked scans and click **Image → Rotate → Deskew** to straighten text lines automatically.
- **Backup Profiles:** Back up your custom NAPS2 profiles by saving `%APPDATA%\NAPS2\config.xml`.

---

*If this guide helped revive your scanner on Windows 11, consider giving the repository a ⭐ so others can find it more easily!*

---

### 🔧 More Windows 11 Guides & Hardware Audits
Looking for more practical Windows 11 fixes, USB speed audits, and hardware diagnostics? Check out my **[Windows 11 Guides & Hacks Repository](https://github.com/etutorialguru/windows-11-guides)**.

