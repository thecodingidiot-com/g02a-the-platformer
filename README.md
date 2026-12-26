# g02a-the-platformer

Companion repository for **g02a — The Platformer** at
[thecodingidiot.com](https://thecodingidiot.com).

---

## Open it with nothing installed

`.devcontainer/` describes the whole toolchain: the compiler, valgrind,
SDL2 and Pillow, plus a desktop in a browser tab where the game's window
opens. Three ways to use it, the same files each time:

- **In the browser:** [open in GitHub Codespaces](https://codespaces.new/thecodingidiot-com/g02a-the-platformer).
  A terminal opens with everything built. When port 6080 appears, open it,
  then run the game from the terminal; its window shows in that tab.
- **VS Code on your machine:** needs Docker or Podman and the *Dev
  Containers* extension. Open the cloned folder; VS Code offers **Reopen in
  Container** (or `F1` → *Dev Containers: Reopen in Container*). With
  Podman, set *Dev › Containers: Docker Path* to `podman` first. The game's
  window is at <http://localhost:6080>.
- **Just a container:**

  ```bash
  podman build -t tci-g02a .devcontainer          # or docker
  podman run --rm -it -p 127.0.0.1:6080:6080 -v "$PWD:/work:Z" \
    -v g02a-practice:/root/g02a-practice -w /work tci-g02a bash
  desktop.sh                                      # inside: the browser desktop
  make -C solution/libtci re && cd solution && bash gen_assets.sh && make re
  ./platformer ../fixtures/level1.txt
  ```

  and open <http://localhost:6080>.

Already inside the container? [START.md](START.md) says what to do next.

Already have SDL2 and a compiler? None of this is needed; the steps below
work on your own machine as they always did.

---

## Follow my journey

Working through g02a alongside the implementation pages? Build
`platformer` step by step, then run the tester.

You write the sources. Clone this repository — the tester, the levels,
`libtci/` and the art generator come from it — and make your own folder:

```bash
git clone https://github.com/thecodingidiot-com/g02a-the-platformer.git
cd g02a-the-platformer
mkdir -p ~/g02a-practice/solution
cp -r test.sh fixtures ~/g02a-practice/
cp -rL solution/libtci solution/gen_assets.sh ~/g02a-practice/solution/
cd ~/g02a-practice/solution
```

When your build is complete, from `~/g02a-practice/solution/`:

```bash
bash gen_assets.sh
bash ../test.sh
```

All tests must pass before the chapter is complete.

---

## Start at any page

`steps/` holds the program as it stands at the end of each chapter page,
so you can begin anywhere without having written the pages before it.
To start on page 05, copy the end of page 04 into your own folder and build
it, from the repository's root (files of the same name there are
overwritten):

```bash
mkdir -p ~/g02a-practice/solution
cp -r test.sh fixtures ~/g02a-practice/
cp fixtures/level1.txt ~/g02a-practice/solution/
cp -rL steps/04-sprites-and-input/. ~/g02a-practice/solution/
cd ~/g02a-practice/solution
make -C libtci re
bash gen_assets.sh
make re
./platformer level1.txt
```

Page 01 starts from nothing but `libtci/`; pages 02 and 03 both start from
`steps/01-setup`, since page 02 only generates the art.

`-L` copies the shared `libtci/` and `gen_assets.sh` (symlinks to
`solution/`'s) as real files, so the copy stands on its own.

| folder | the end of page | what you see when it runs |
|---|---|---|
| `steps/01-setup` | 01 Setup (and 02, which writes no C) | an empty blue window |
| `steps/03-the-tile-map` | 03 The Tile Map | the map; nothing moves |
| `steps/04-sprites-and-input` | 04 Sprites and Input | the player walks, and walks off the ground |
| `steps/05-platform-physics` | 05 Platform Physics | the player falls through the ground at once |
| `steps/06-collision-first-try` | 06 Collision, before its two fixes | it stands, but flickers, and drifts past the left edge |
| `steps/06-collision` | 06 Collision | it stands, walks and jumps |
| `solution/` | 07 The Camera | the finished game |

Each folder has every file; one whose code a later page writes says so in
a comment. The bugs in `05` and `06-collision-first-try` are the ones the
chapter fixes, kept on purpose. The chapter page plays each of them in
the browser.

---

## Follow your journey

Building `platformer` independently? Here is the full project brief.

A 2D side-scrolling platformer:

- A tile map, loaded from a plain-text file (`width height`, then one
  character per tile: `.` empty, `#` ground, `=` platform, `S` start,
  `G` goal), wider than the window.
- A player that walks, jumps, and falls under gravity, colliding
  correctly against the tile grid (AABB, one axis resolved at a time).
- A camera that follows the player and scrolls the view, clamped so it
  never shows past the edges of the map.
- Sprite animation: idle, a two-frame walk cycle, and a jump frame,
  facing whichever direction the player last moved.

Source is split by concern, one file per module:

| File | Contents |
| --- | --- |
| `main.c` | SDL2 init, the game loop (event → update → render), cleanup |
| `map.c` / `map.h` | load a tile map, tile queries — no SDL2 anywhere |
| `player.c` / `player.h` | physics, collision resolution, animation state — no SDL2 function calls |
| `camera.c` / `camera.h` | follow + clamp + the world-to-screen transform |
| `render.c` / `render.h` | the only file that calls actual SDL2 drawing functions |

`map.c`, `player.c`, and `camera.c` never call an SDL2 function — only
compile-time constants/types from `<SDL2/SDL.h>` where needed — so
they link into a test binary with no SDL2 library at all.

Build and test your own version first. Use `solution/` to compare
once you are done, not before.

---

## Building the solution

```bash
cd solution
make -C libtci re
bash gen_assets.sh
make re
./platformer ../fixtures/level1.txt
```

Controls: Left/Right arrows to move, Space to jump, Escape or closing
the window to quit.

`gen_assets.sh` needs Python3 + Pillow:

```bash
sudo apt install python3-pil
```

---

## What the tester checks

**Build** — the real game compiles and links with zero warnings.

**A standalone logic tester** — `map.o`, `player.o`, and `camera.o`
compiled and linked with `libtci.a` alone, no SDL2 at all, asserting
real outcomes against `fixtures/test-map.txt`:

- Falling from above onto open ground lands exactly on the ground
  tile, `on_ground` true.
- Falling onto a floating platform lands exactly on the platform tile,
  `on_ground` true.
- Walking into a two-tile wall stops exactly at its edge, still
  grounded.
- The camera clamps at both the left and right edges of the map.

**`platformer`** — runs its event loop for two seconds under a
headless (`SDL_VIDEODRIVER=dummy`) video driver without crashing. A
smoke test, not a visual check — actually playing the level is done by
running it yourself.

---

## License

MIT License. See [LICENSE](LICENSE).
