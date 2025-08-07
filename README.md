# Desktop Organizer Script

A Python script to automatically organize files on your desktop by moving them into categorized folders.

## Features

- Automatically sorts files into predefined categories (Images, Documents, Videos, etc.)
- Handles locked files gracefully (skips them with a warning)
- Progress bar visualization using `tqdm`
- Cross-platform compatibility (Windows/macOS/Linux)
- Creates necessary folders if they don't exist
- "Others" category for unrecognized file types

## Supported File Categories

| Category    | File Extensions                                      |
| ----------- | ---------------------------------------------------- |
| Images      | .jpg, .jpeg, .png, .gif, .bmp, .svg, .webp           |
| Documents   | .pdf, .docx, .doc, .xlsx, .pptx, .txt, .csv          |
| Videos      | .mp4, .mov, .avi, .mkv, .flv, .wmv                   |
| Audio       | .mp3, .wav, .ogg, .m4a, .flac                        |
| Archives    | .zip, .rar, .7z, .tar, .gz                           |
| Executables | .exe, .msi, .dmg, .pkg, .sh                          |
| Code        | .py, .js, .html, .css, .cpp, .java, .json, .cs, .pkt |
| Sprites     | .ase, .pxo, .aseprite, .kra                          |
| Shortcuts   | .lnk                                                 |
| Others      | (Any unrecognized file types)                        |

## Prerequisites

- Python 3.x
- Required packages: `tqdm`

Install dependencies with:

```bash
pip install tqdm
```

Usage

Save the script as organize_desktop.py

Run the script:

```bash
python organize_desktop.py
```

The script will:

- Scan your desktop for files

- Create category folders if they don't exist

- Move files to their appropriate folders

- Display a progress bar during the process

- Skip any locked files (files currently in use)

## Notes

- The script only organizes files, not folders

- Hidden files (starting with '.') are ignored

- If the script fails to move a file, it will display an error message and continue

- You can customize the categories by editing the file_categories dictionary in the script

## Customization

To add or modify file categories, edit the file_categories dictionary in the script. The format is:

```python
file_categories = {
    "CategoryName": [".ext1", ".ext2", ...],
    ...
}
```

## License

Free to use and modify. No warranties provided.
