# You're in

Everything is installed and built: the compiler, SDL2, valgrind, Pillow,
`libtci`, and the game's art. The terminal below is in this repository's
root. No terminal? *Terminal → New Terminal*.

## 1. Open the game's window

Open the **Ports** panel, next to the Terminal. Port 6080, *Game window*:
click the globe beside it. A black desktop opens in a new browser tab: it
stays empty until you run the game, whose window then shows up there. Keep
that tab.

*502 Bad Gateway* instead? The desktop is still starting; the port is listed
before anything answers on it. Wait a few seconds and reload the tab. Still
502 after a minute? Run `desktop.sh` in the terminal, then reload.

## 2. Go back to the chapter

Setup's next step is a folder of your own, `~/g02a-practice/`, where you write
the chapter:

```bash
mkdir -p ~/g02a-practice/solution
cp -r test.sh fixtures ~/g02a-practice/
cp -rL solution/libtci solution/gen_assets.sh ~/g02a-practice/solution/
cd ~/g02a-practice/solution
make -C libtci re
```

Every page after that works in `~/g02a-practice/solution/`;
`code -a ~/g02a-practice` adds the folder to the Explorer. The chapter:
https://thecodingidiot.com/en-GB/chapters/g02a-the-platformer/01-setup

Starting on a later page? The README's *Start at any page* has the commands,
which copy the end of the page before yours into `~/g02a-practice/solution/`.

## Or just play the finished game first

```bash
(cd solution && make re && ./platformer ../fixtures/level1.txt)
```

Arrows to move, Space to jump, Escape to quit. It plays in the desktop tab.
