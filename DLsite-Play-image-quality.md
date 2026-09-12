Manga/CG works downloaded via DLsite Play are always compressed, and will always be worse quality than the original source.
If you have the option of using the original source (i.e. doujin works that don't require the dedicated viewer for `.dlst` or `.cpd`), you should use that instead of downloading images via DLsite Play.
For works where you have to use DLsite Play, this page contains a quick summary of what will give the best possible quality with `dlsite-async`.

## Legacy playfile images (and legacy PDF) (`PlayAPI.download_playfile()`)

This is the default viewer for most doujin manga/CG works, including doujin works that are dedicated viewer/browser view only.

- `PlayFile.type == "image"`
- `PlayFile.type == "pdf"`
    - Legacy `pdf` type is handled like an extra directory level, with one image per page (DLsite Play does not serve an actual PDF file)
- `optimized` images are (usually low quality) JPEGs with a fixed long edge size (up to 1280px).
    - Images are scaled down to fit within the maximum long edge size.
    - Images are scrambled using Mersenne Twister PRNG with a fixed seed to determine the tile order.
    - The fixed edge size means for works which include double page spreads merged into a single image (with double the normal page width), the resulting spread is treated as a single image in the Play API and resized/recompressed to a worse quality image than a typical page
- Use the `dlsite-async` defaults (JPEG with `quality="keep"` after descrambling).

## Ebook viewer (`EbookSession.download_page()`)

This is the default viewer for most commercial works, webtoons, and all voice comics.

- `PlayFile.type == "ebook_fixed"/"ebook_webtoon"/"voicecomic_v2"`
- Images are WebP (with lossy compression)
    - For commercial manga, image size usually matches the original size from `.dlst` (i.e. `1500px` long edge)
    - Images may be scaled down, but max edge length is much larger than legacy playfile images.
        - In testing, have seen comipo works with images up to `2048px` long edge
        - In testing, for dedicated viewer works, image size matches original size from `.dlst` (`1500px` long edge for `books/` commercial manga)
    - Image data is obfuscated with XOR key that is retrieved via the viewer API
- Use `dlsite-async` defaults when possible (original de-obfuscated WebP)
- If WebP is not an option for however you intend to use/view the image, prefer convert with:
    1. PNG - very large file size relative to WebP, but visually identical to the WebP
    2. JPEG with `dlite-async` default `quality=95` - larger file size than WebP but smaller than PNG, with some loss of quality relative to WebP (there's no point to using `quality=100` here, when starting from an already compressed WebP, you are better off just using PNG instead of JPEG with `quality=100`)
    3. JPEG with lower qualities

## CSR fixed-layout epub viewer (`EpubFixedSession.download_page()`)

This was the default viewer for most commercial `books/` works prior to the v3 API update, but now appears to be deprecated in favor of the ebook viewer

- `PlayFile.type == "epub_fixed"` (legacy type `epub` is deprecated)
- Images are JPEGs with a fixed long edge size
    - Images are scrambled with tile order returned in the CSR viewer API metadata
- Use the `dlsite-async` defaults (JPEG with `quality="keep"` after descrambling).

## CSR-R reflowable-layout epub viewer

This is the default viewer for commercial novel works

- `PlayFile.type == "epub_reflowable"`
- Images are any format which can be embedded in EPUB3 `.epub`
- Both images and novel (xhtml) pages are obfuscated for non-free works, deobfuscation for both text and images is done automatically in `dlsite-async` when applicable
    - Images are obfuscated by XOR-ing the first 100 bytes of the image data with key retrievable through the CSR API
    - Text is obfuscated by substitution cipher for hiragana, katakana and a limited set of kanji characters (all other unicode characters are not obfuscated). Substitution key is based on Xorshift PRNG with a seed value retrievable from the CSR-R epub metadata

## Dedicated viewer side note

Now that DLsite is killing `.dlst`/`.cpd` dedicated viewer works in favor of browser/Play viewer only works this is mostly irrelevant (and `dlsite-async` does not do anything with these file types).

DLsite `.dlst` dedicated viewer archives for commercial manga/CG (`books/` site) works contain JPEG images compressed from the original source with `quality=100` (i.e. JPEG "near-lossless").
The highest quality option for these dedicated viewer works is to get the original JPEGs out of the `.dlst` file.

- `.dlst` is a basic archive format where each image file is encrypted with AES-128 in CBC mode.
- The AES key and IV are fixed per `.dlst` archive, where each image can be decrypted with the same key and IV. (This is done in order to let the dedicated viewer skip to whatever page the user wants to view without having to decrypt the entire archive file.)
- If you have access to the key and IV for an archive, extracting the original JPEGs is [straightforward](https://github.com/bhrevol/dlsite-utils/blob/b38d96d6c78ba78ee30db1462f0d77d098c1669c/src/dlsite_utils/dlst.py)

Note that most of the tools floating around that required old versions of the dedicated viewer do not work this way.
For the most part, they all relied on either taking a screen capture of the viewer, or reading the uncompressed image which was being rendered in the viewer from memory.
In both cases the tool would end up with a bitmap that depends on the size/scaling of the viewer window, which may not actually be the same uncompressed bitmap you would get by reading the original JPEG from the `.dlst` archive.