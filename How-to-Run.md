1: How to Run

# How to Run the Automated File Organizer

Follow these steps to run the script and organize your files:

## Prerequisites
- Install Python 3.6 or higher.
- Ensure you have the `os` and `shutil` modules (these come pre-installed with Python).

## Steps
1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/Sathiyapriyanthangavel/AUTOMATED_FILE_ORGANIZER.git
   cd AUTOMATED_FILE_ORGANIZER

2. Run the script:
    python file_organizer.py

3. Enter the path to the directory you want to organize when prompted, e.g., /Users/yourusername/Downloads.

4. The script will:
 - Create subdirectories (Videos, Audio, etc.) if they don’t exist.
 - Move files into the appropriate subdirectory based on their extensions.
 - Check the directory to see your organized files!

Example

Input:
/Downloads
   - movie.mp4
   - song.mp3
   - image.png
   - document.pdf
   - script.py
   - installer.exe

Output:
/Downloads
   /Videos
      - movie.mp4
   /Audio
      - song.mp3
   /Images
      - image.png
   /Documents
      - document.pdf
   /Programs
      - script.py
   /Software
      - installer.exe

---

#### **Guide 2: Customization**
**Page Title:** Customization

**Content:**
```markdown
# Customizing the Automated File Organizer

You can easily customize the script to add new categories or change the file extensions it recognizes.

## Steps to Customize
1. Open the script (`file_organizer.py`) in any text editor.

2. Locate the `categories` dictionary:
   ```python
   categories = {
       "Videos": ['.mp4', '.mov', '.mkv', '.webm'],
       "Audio": ['.mp3', '.aac', '.m4a'],
       "Images": ['.png', '.jpeg', '.jpg'],
       "Documents": ['.pdf', '.docx', '.pptx', '.doc'],
       "Programs": ['.py', '.c', '.cpp', '.java'],
       "Software": ['.exe']
   }

3. Add or modify categories and file extensions:

"Archives": ['.zip', '.rar', '.7z']

4. Save the script and rerun it to apply the changes.

---
### **4. Organize the Wiki**
- Add a **Table of Contents** to the Home page, linking to all guides:
   ```markdown
   # Table of Contents
   - [How to Run](./How-to-Run)
   - [Customization](./Customization)
   - [Contributing](./Contributing) *(optional)*



