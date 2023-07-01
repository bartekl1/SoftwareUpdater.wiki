# Korzystając ze skryptu

## Wymagania
- Python 3

## Kompilowanie
1. Sklonuj kod źródłowy.
```bash
git clone https://github.com/barteklorenc/SoftwareUpdater.git
```
2. Uruchom plik `compile.py`.
```bash
py compile.py
```

# Ręczne

## Kompilowanie

### Wymagania
- Python 3
- Pakiety Python z pliku `requirements.txt` \
Możesz je zainstalować korzystając z poniższego polecenia.
```bash
pip install -r requirements.txt
```
- PyInstaller \
Możesz zainstalować go korzystając z poniższego polecenia.
```bash
pip install pyinstaller
```

### Kompilowanie
1. Sklonuj kod źródłowy.
```bash
git clone https://github.com/barteklorenc/SoftwareUpdater.git
```
2. Skompiluj korzystając z PyInstaller.
```bash
pyinstaller --noconsole --onefile --windowed --icon="img/elephant.ico" --hidden-import=customtkinter --hidden-import=PIL --hidden-import=requests --add-data="img;img/" --add-data="<CUSTOMTKINTER_PATH>;customtkinter/" SoftwareUpdater.py
```
- Zastąp `<CUSTOMTKINTER_PATH>` ścieżką customtkinter. Możesz ją sprawdzić używając `pip show customtkinter`, polecenie wyświetli lokalizacje, do której należy dodać `customtkinter`.
3. Plik `SoftwareUpdater.exe` powinien znajdować się w folderze `dist`.

## Tworzenie instalatora

### Wymagania
- NSIS

### Kompilowanie
1. Sklonuj kod źródłowy.
```bash
git clone https://github.com/barteklorenc/SoftwareUpdater.git
```
2. Skompiluj skrypt NSIS.
```bash
makensis setup.nsi
```
3. Plik `SoftwareUpdaterSetup.exe` powinien znajdować się w folderze `dist`.