Sometimes, one may want to create an independent executable binary.  
Here's how...

### 1. Start a Python3 virtual environment

```
python3 -m venv py3venv
source py3venv/bin/activate
```

### 2. Download the two Python packages required

```
pip3 install pyinstaller ctypesgen
```

### 3. Build the ctypesgen script into a ctypesgen binary, using pyinstaller

```
pyinstaller --onefile ./py3venv/bin/ctypesgen
```

A standalone native executable will now be available at `./dist/ctypesgen`.

----

For more details, refer to [how pyinstaller works](https://pyinstaller.readthedocs.io/en/stable/operating-mode.html#how-the-one-file-program-works).