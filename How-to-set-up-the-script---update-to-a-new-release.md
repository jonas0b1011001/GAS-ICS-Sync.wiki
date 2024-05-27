## Initial Installation

### 1. Make a Local Copy

To begin, create a local copy of the project:

1. Click on the project overview icon on the left (ⓘ icon).
2. Click the "Copy" icon (two files on top of each other) on the top right to make a copy of the project.

### 2. Configure Settings

Next, configure the script settings:

1. Open the `Settings.gs` file.
2. Adjust the configuration options as per your requirements (e.g., sync interval, email settings).

### 3. Install the Script

To install the script, ensure `Main.gs` is open and follow these steps:

1. Ensure that the dropdown menu to the right of "Debug" says "install".
2. Click the "Run" button to install the script.
3. After the installation is complete, a sync will be started automatically.

### 4. Authorize the Script

You will be prompted to authorize the script:

1. Click "Advanced" > "Go to GAS-ICS-Sync (unsafe)".
2. Follow the on-screen prompts to complete the authorization.
3. For detailed steps, refer to this [video tutorial](https://youtu.be/_5k10maGtek?t=1m22s).

### 5. Sync Calendars

To start the sync immediately:

1. Change the dropdown menu to the right of "Debug" from "install" to "startSync".
2. Click "Run".
3. The script will now sync your calendars based on the configured settings.

### 6. Uninstall the Script

To stop the script:

1. Change the dropdown menu to the right of "Debug" from "install" to "uninstall".
2. Click "Run".

## How to Update

To update the script, you have three options:

### Option 1: Manually Update Files

1. Go to the [GitHub repository](https://github.com/derekantrican/GAS-ICS-Sync).
2. Open your existing Google Apps Script project.
3. Manually replace the old files with the new ones from GitHub.

### Option 2: Create a New Copy

1. Go to the [GitHub repository](https://github.com/derekantrican/GAS-ICS-Sync).
2. Click on the link to the latest release.
3. Make a copy of the latest release.
4. Open your existing `Settings.gs` file and copy your current settings.
5. Paste the copied settings into the `Settings.gs` file of the new project.
6. Follow the installation steps above to reinstall and authorize the new script.

### Option 3: Use Git and Clasp (Advanced)

1. Install Git: [https://git-scm.com/](https://git-scm.com/)
2. Install Clasp (Command Line Apps Script): [https://github.com/google/clasp](https://github.com/google/clasp)
3. Clone the repository locally:
   ```bash
   git clone https://github.com/derekantrican/GAS-ICS-Sync.git
4. Navigate to the project directory:
   ```bash
   cd GAS-ICS-Sync
5. Log in to your Google account with Clasp:
   ```bash
   clasp login
6. Create a new Google Apps Script project or use an existing one and link it with Clasp:
   ```bash
   clasp create
or
   ```bash
   clasp clone <SCRIPT_ID>
7. Create a .claspignore file in the project directory and add Settings.gs to prevent your settings from being overwritten.
8. Push the local files to Google Apps Script:
   ```bash
   clasp push
9. Follow the installation steps above to reinstall and authorize the updated script.