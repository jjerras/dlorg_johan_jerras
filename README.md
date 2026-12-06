# dlorg README

## What is dlorg?
**dlorg** is a Bash script that automatically scans your downloads folder and organizes files by type, moving each file to its corresponding category folder. File types are determined by their file extensions. Files with an extension that does not match any category—and are not excluded—will be moved to the `07_other` folder.

## Requirements
- A Linux operating system
- Bash 4 or newer
- `inotifywait` (from `inotify-tools`) installed for automation to work

## Installation & Usage

### 1. Install dependencies
Install `inotify-tools` using your distribution's package manager (or build it from the [GitHub – inotify-tools](https://github.com) repository):

```bash
# Debian / Ubuntu
sudo apt install inotify-tools

# Fedora
sudo dnf install inotify-tools

# Arch Linux
sudo pacman -S inotify-tools
```

### 2. Download and run
Clone the repository, make the script executable, and start it:

```bash
git clone https://github.com<your-username>/dlorg.git
cd dlorg
chmod +x dlorg.sh
./dlorg.sh
```

### Example output
```text
dlorg: Watching /home/user/Downloads (Ctrl+c to stop)
dlorg: invoice.pdf -> 02_presentation/invoice.pdf
dlorg: vacation.jpg -> 03_image/vacation (1).jpg
```

---

## Script Structure and Main Functions

### 1. Setup

#### `WATCH_DIR` & `FALLBACK_CATEGORY`
1. Declaring the directory where **dlorg** operates, called **`WATCH_DIR`**.
   - Default `WATCH_DIR` is set to `$HOME/Downloads`.
2. Declaring the directory where unidentified file types are moved, called **`FALLBACK_CATEGORY`**.
   - Default `FALLBACK_CATEGORY` is set to `$HOME/Downloads/07_other`.

![WATCH_DIR](screenshots/watch_dir.png)

3. Declaring excluded extensions and files.
4. Declaring file categories, folder names, and their included file extensions.
5. Checking for the required `inotify-tools` package.

#### Excluded Files
The following files and file types are excluded by **dlorg** and will not be affected by its actions. You can add or remove extensions by editing the following section of the script (use with care):

![Excluded files and extensions](screenshots/excluded.png)

### 2. Tools

#### Categorization
1. `get_extension` extracts the filename and extension by cleaning and separating them, using `.` as the separator.
   - *Files without a `.` in their filename will not be affected by dlorg.*
2. Excluded extensions and files are identified and ignored by the script.
3. `get_category` sorts the extensions into either their corresponding category or the **`FALLBACK_CATEGORY`**.

#### Naming
1. `get_unique_path` is a local function that determines a file's unique path using the target directory and by separating the base name from the extension.
2. If a file with the same name already exists, the new file is renamed using an incremental counter: `filename (1).ext`, `filename (2).ext`, and so on.
3. Prints the resulting unique path.

### 3. Worker – "The Engine"
1. `process_file` receives the file path and verifies that it is a valid, regular file and not excluded.
2. Determines the `category` from the `extension`.
3. Determines the `destination_dir` from `WATCH_DIR` and `category`.
4. Ensures the destination directory exists; otherwise, **dlorg** creates it automatically.
5. Determines the `destination_path` using `get_unique_path`, `destination_dir`, and `filename`.
6. Uses `mv -n` (*no-clobber*) as an extra guardrail to ensure **dlorg** never overwrites existing files.

![Category and full path](screenshots/category.png)

### 4. Driver

#### Check and Control
1. Runs the dependency check to verify that `inotifywait` is available.
2. Checks that `WATCH_DIR` exists; otherwise, **dlorg** creates the directory.
3. Scans `WATCH_DIR` for any pre-existing files before starting the automated background watcher.
   - *dlorg does not scan inside subdirectories.*
4. Identified file paths are passed to the `process_file` function.

#### The Realtime Watcher
1. Runs continuously in the background, monitoring `WATCH_DIR` for newly created or moved files (`close_write` and `moved_to` events).
2. Identified file paths are passed to the `process_file` function.

![inotifywait loop](screenshots/inotifywait.png)

### 5. Start
- Ensures the script only executes `main` when run directly (`[[ "${BASH_SOURCE[0]}" == "$0" ]]`).
- Allows individual functions to be sourced and tested in another environment without starting the watcher loop.

![Start guard](screenshots/start.png)

---

## Supported Categories, Folders, and File Types
*(Default settings – recommended)*

| Category | Folder Name | Supported File Extensions |
| :--- | :--- | :--- |
| **Document** | `01_document` | `.docx`, `.doc`, `.txt`, `.odt`, `.rtf`, `.md` |
| **Presentation** | `02_presentation` | `.pdf`, `.ppt`, `.pptx` |
| **Image** | `03_image` | `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.tiff` |
| **Audio** | `04_audio` | `.mp3`, `.wav`, `.flac`, `.aac`, `.ogg`, `.m4a`, `.aiff` |
| **Video** | `05_video` | `.mp4`, `.mkv`, `.avi`, `.mov`, `.flv`, `.wmv`, `.webm` |
| **Data** | `06_data` | `.csv`, `.json`, `.xml`, `.yaml`, `.sql`, `.db`, `.sqlite`, `.xls`, `.xlsx` |
| **Other** | `07_other` | *Fallback for unmatched, non-excluded file extensions* |

### Editing Categories
You can add or remove a file type from a category by editing the `declare -A FILE_CATEGORY` section of the script:

![file_category](screenshots/file_category.png)

![Adding new file types](screenshots/add_filetype.png)
