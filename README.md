# hcd62121 web emulator

Static web UI for the hcd62121 emulator of the Casio CFX-9850G/GB Plus.

Open <https://codyps.github.io/calc-link-web/> and load your own CPU ROM
(`hcd62121.bin`, 32 KB) and calculator ROM (`r27v802d-34.lsi2`, 512 KB or
1 MB).  The ROMs stay in your browser (IndexedDB) and are never uploaded.

The page is the built `hcd62121/web` directory; the WebAssembly core is built
from the hcd62121 Rust crate with `wasm-bindgen`.
