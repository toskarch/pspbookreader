# PSP Book Reader

## Build (PC with Docker), run inside this folder
    docker run --rm -v "$PWD:/src" -w /src pspdev/pspdev sh -c "apk add --no-cache make; make"
With a local PSPDEV install, just run `make`.

## Install (PSP with custom firmware, or the PPSSPP emulator)
Copy EBOOT.PBP and the books folder to ms0:/PSP/GAME/BookReader/

## Add books
DRM-free .epub or UTF-8 .txt files, one folder per genre: books/Romance/My Book.txt

## Controls
- Library: Up/Down select, X open, L/R genre, START settings
- Reader: Left/Right or L/R turn page, Up/Down text size, Triangle night/light, Square grayscale, O back
