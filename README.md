[READ_ME_FIRST_INSTALLATION_GUIDE.txt](https://github.com/user-attachments/files/29124127/READ_ME_FIRST_INSTALLATION_GUIDE.txt)
Ollama Webstory Translator - Read Me First
==========================================

This folder contains a Windows desktop tool for downloading Chinese webstory chapters, translating them locally through Ollama, proofreading/repairing translations when needed, and saving each chapter as a separate text file.

The package includes two ways to use the program:

1. Run the program directly from the folder.
2. Build a Windows installer that installs the program and helps configure Ollama, the model folder, and the translation output folder.

No webstory URL is pre-filled in the release configuration. Each user should enter their own table-of-contents URL in the app before running chapter discovery or downloading chapters.


What the Program Does
---------------------

The program is designed around a download-first translation workflow:

1. Read a webstory table-of-contents page.
2. Find chapter links.
3. Download and clean chapter text.
4. Save the cleaned Chinese chapters locally.
5. Translate saved chapters through Ollama on the local computer.
6. Optionally proofread or repair incomplete translations.
7. Save one finished English .txt file per chapter.
8. Keep progress in state.json so stopped runs can resume later.

The recommended workflow is:

1. Enter the table-of-contents URL.
2. Choose where finished translations should be saved.
3. Test Ollama.
4. Test chapter discovery.
5. Download all missing chapters.
6. Preview a cleaned chapter.
7. Translate saved chapters.


What Runs Locally
-----------------

Translation runs locally through Ollama at:

http://127.0.0.1:11434

127.0.0.1 means the local computer. The translation text is sent to the local Ollama server, not to a remote translation API by this app.

Internet access is still used for:

1. Downloading webstory chapter pages.
2. Installing Ollama, if the installer option is used.
3. Pulling/downloading the selected Ollama model.

After Ollama and the model are installed, translation itself can run locally. Downloading new chapters still requires internet access.


Main Files
----------

BUILD_WINDOWS_EXE.bat
    Builds the no-console Windows executable version of the app.

BUILD_WINDOWS_INSTALLER.bat
    Builds the installer package. The generated installer appears in installer_output.

run_gui.bat
    Starts the app from source using Python. This is useful for testing before building the EXE.

run_gui_no_console.vbs
    Starts the GUI without leaving a command window open. This is a launcher, not a packaged EXE.

install_windows.bat
    Installs the Python packages needed to run the app from source.

config.yaml
    Stores app settings such as the table-of-contents URL, output folder, Ollama URL, selected model, and model folder.

prompt.txt
    Stores the translation prompt. Users can edit this to add name rules, term rules, and style requirements.

HELP_GUIDE.txt
    Contains usage tips, recommended running orders, speed notes, and troubleshooting guidance.

installer/Install-App.ps1
    PowerShell installer script used by the installer build process.


Direct Use Without Building an Installer
----------------------------------------

Use this if you only want to run the tool on your own computer.

1. Extract the ZIP to a normal folder, for example:

   G:\OllamaWebstoryTranslatorSource

2. Double-click:

   install_windows.bat

3. Double-click:

   run_gui.bat

4. In the app, open Options and set:

   - Webstory table-of-contents URL
   - Finished translation output folder
   - Ollama model name
   - Ollama model storage folder, if needed

5. Go to the Ollama menu or Ollama setup area and test Ollama.

6. Pull/install a model if needed.

7. Test chapter discovery.

8. Download all missing chapters.

9. Preview cleaned chapter text.

10. Translate saved chapters.


Building the Windows EXE
------------------------

Use this if you want a normal application folder with an .exe file.

1. Extract the ZIP on a Windows computer.

2. Double-click:

   BUILD_WINDOWS_EXE.bat

3. When the build finishes, the EXE should be created here:

   dist\OllamaWebstoryTranslator\OllamaWebstoryTranslator.exe

4. Run that EXE to open the app.

The EXE is built with PyInstaller. If Windows Defender or another antivirus scans the generated EXE the first time, opening it may take longer than normal.


Building the Installer
----------------------

Use this if you want a setup file that installs the app and walks the user through the required locations.

1. Extract the ZIP on a Windows computer.

2. Double-click:

   BUILD_WINDOWS_INSTALLER.bat

3. When the build finishes, the installer should be created here:

   installer_output\OllamaWebstoryTranslator_Setup.exe

4. Run the installer EXE.


What the Installer Does
-----------------------

The installer is intended to reduce manual setup. It can:

1. Ask where to install the application.
2. Ask where finished translations should be saved.
3. Ask where Ollama models should be stored.
4. Ask which Ollama model should be used.
5. Install the application files.
6. Install Ollama if Ollama is missing and the user allows it.
7. Set the OLLAMA_MODELS user environment variable to the chosen model folder.
8. Create the chosen translation output folder.
9. Pull/download the selected Ollama model if requested.
10. Create a desktop shortcut to the application.
11. Leave the webstory URL empty so the user can enter their own URL.

The installer may need internet access to download Ollama or pull an Ollama model. Large models can take time and disk space.


Important Installer Notes
-------------------------

Changing the Ollama model folder affects future model downloads. If Ollama was already running, quit Ollama from the Windows system tray and reopen it after changing the model folder.

If a model was already installed on another drive, setting a new model folder does not automatically move the old model. The usual safe approach is:

1. Set the new model folder.
2. Restart Ollama.
3. Pull the model again.
4. Confirm the model appears in ollama list.
5. Remove the old model copy only after the new setup is confirmed.

The app's webstory URL field is intentionally blank in the release config. This prevents one user's story URL from being forced onto another user's setup.


Recommended Model Choices
-------------------------

For better translation quality:

qwen2.5:14b

For faster testing or weaker hardware:

qwen2.5:7b

If translations are incomplete or only the first few sentences are translated, reduce the chunk size in Options. Recommended starting values:

Max source characters per chunk: 2200
Retry chunk size: 1000
Proofread mode: fast

For maximum completeness on difficult chapters:

Max source characters per chunk: 1500
Retry chunk size: 700
Proofread mode: full

This will be slower but can reduce partial translations.


Recommended Running Order Inside the App
----------------------------------------

Fresh setup:

1. Open Options.
2. Enter the table-of-contents URL.
3. Choose the finished translation folder.
4. Choose the Ollama model.
5. Save settings.
6. Test Ollama.
7. Pull/install the model if needed.
8. Test chapter discovery.
9. Download all missing chapters.
10. Preview cleaned chapter.
11. Translate saved chapters.

For a story that was already downloaded:

1. Test Ollama.
2. Preview cleaned chapter.
3. Translate saved chapters.

For continuing after stopping:

1. Open the app.
2. Click Translate Saved Chapters or Start Download-Then-Translate.
3. The app should use state.json and cached files to avoid redoing completed work.

For fixing earlier incomplete translations:

1. Back up the output folder if needed.
2. Use Reset Progress.
3. Lower chunk size.
4. Re-run Translate Saved Chapters.


Output Folders
--------------

raw_chapters
    Stores cleaned Chinese source chapters.

draft_translations
    Stores draft chunks and cached intermediate translation work.

final_translations or the chosen output folder
    Stores final English .txt translations.

logs
    Stores diagnostic logs if something fails.

state.json
    Stores progress. If chapters were marked complete incorrectly, use Reset Progress from the app or delete state.json after backing up anything important.


Troubleshooting
---------------

Ollama is reachable, but no models are installed:

    Click Pull/Install Model, or run:

    ollama pull qwen2.5:14b

The selected model is installed on the wrong drive:

    Set the model folder in the app or with OLLAMA_MODELS, restart Ollama, then pull the model again.

Only the first few sentences translate:

    Lower Max source characters per chunk and Retry chunk size. Use Preview Cleaned Chapter to confirm the full source was downloaded first.

Non-chapter text is being translated:

    Use Preview Cleaned Chapter before translating. If site navigation or ads appear, adjust extraction/cleanup rules or report the problematic sample.

The app says chapters are already completed but the output is wrong:

    Use Reset Progress, then re-run translation.

A command window appears:

    Use run_gui_no_console.vbs, or build the EXE with BUILD_WINDOWS_EXE.bat and run the generated executable.

The installer cannot download a model:

    Open Command Prompt and run:

    ollama pull qwen2.5:14b

    Then reopen the app and click Test Ollama.


Uninstalling
------------

If installed through the generated installer, remove the application folder chosen during installation.

If a desktop shortcut was created, delete the shortcut manually.

Ollama and downloaded models are not automatically removed by deleting the app folder. This is intentional, because other local tools may also use Ollama.

To remove a model manually, use:

ollama rm model-name

For example:

ollama rm qwen2.5:14b


Responsible Use
---------------

Only download and translate material that you have permission to use. Keep polite download delays enabled when downloading many chapters from a website.

Quality Features
----------------
The app includes quality presets: fast, balanced, high_quality, and maximum_quality. Choose a preset in Options > Translation Options, click Apply Preset, then Save Settings.

The glossary file is user-selectable. The recommended glossary CSV format is source,target,note. Put the original Chinese term in source and the exact English term in target. The app injects only relevant glossary terms into each chunk and can warn when required glossary targets are missing.

Proofread mode can be set to off, fast, or full. Full mode runs a second source-vs-draft proofreading pass for every chunk.

Completeness QA warnings and glossary/name consistency QA warnings can both be turned off in Options.

