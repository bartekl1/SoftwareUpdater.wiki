# Using script

## Requirements
- Python 3

## Building
1. Clone source code.
```bash
git clone https://github.com/barteklorenc/SoftwareUpdater.git
```
2. Run `compile.py` file.
```bash
py compile.py
```

# Manual

## Building

### Requirements
- Python 3
- Python packages in `requirements.txt` file \
You can install them using following command.
```bash
pip install -r requirements.txt
```
- PyInstaller \
You can install it using following command.
```bash
pip install pyinstaller
```

### Building
1. Clone source code.
```bash
git clone https://github.com/slonindyjski/SoftwareUpdater.git
```
2. Compile using PyInstaller.
```bash
pyinstaller --noconsole --onefile --windowed --icon="img/elephant.ico" --hidden-import=customtkinter --hidden-import=PIL --hidden-import=requests --add-data="img;img/" --add-data="<CUSTOMTKINTER_PATH>;customtkinter/" SoftwareUpdater.py
```
- Replace `<CUSTOMTKINTER_PATH>` with the path of customtkinter. You can check it using `pip show customtkinter`, it will display location add `customtkinter` to it.
3. You should have `SoftwareUpdater.exe` file in `dist` folder.

## Creating installer

### Requirements
- NSIS

### Building
1. Clone source code.
```bash
git clone https://github.com/slonindyjski/SoftwareUpdater.git
```
2. Compile NSIS script.
```bash
makensis setup.nsi
```
3. You should have `SoftwareUpdaterSetup.exe` file in `dist` folder.