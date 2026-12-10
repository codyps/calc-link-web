# hcd62121 web emulator

Static web UI for the hcd62121 emulator of the Casio CFX-9850G/GB Plus.

Open <https://codyps.github.io/calc-link-web/>.  The page first looks for
`roms/hcd62121.bin` and `roms/r27v802d-34.lsi2` relative to the page, so a
self-hosted copy can put the dumps there; otherwise it asks for the files and
remembers them in this browser (IndexedDB).  The ROMs are copyrighted, are not
included, and are never uploaded.

The page is the built `hcd62121/web` directory; the WebAssembly core is built
from the hcd62121 Rust crate with `wasm-bindgen`.
