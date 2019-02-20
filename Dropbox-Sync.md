# Dropbox Sync WIP!!


## Dropbox App

First you have to visit [this page](https://www.dropbox.com/developers/apps/create)(login is required) select Dropbox API, Full Dropbox and a name.



## Python Script

Before you can run it, you have to install Dropbox library. I recommend you use a virtualenv to manage dependencies:

```bash
$ pip install dropbox
```

And then copy

```python
from dropbox import Dropbox, files

ACCESS_TOKEN = 'DROPBOX ACCESS TOKEN'
CSV_FILE = "PATH TO CSV FILE"
DROPBOX_PATH = "DROPBOX FOLDER/FILENAME"

def main():
    dpx = Dropbox(ACCESS_TOKEN)

    #/home/pi/ir_profile_tracker/output/drivers.csv
    with open(CSV_FILE, 'rb') as file:
        dpx.files_upload(file.read(),DROPBOX_PATH , mode=files.WriteMode.overwrite)


if __name__ == "__main__":
    main()
```