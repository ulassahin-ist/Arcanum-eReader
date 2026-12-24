<div align="center">
  <table width="100%">
    <tr>
      <td align="center">
        <img src="screenshots/banner.jpeg" alt="Arcanum Banner" width="100%" />
      </td>
    </tr>
  </table>
</div>

<div align="center">
  <table width="140">
    <tr>
      <td align="center">
        <img src="screenshots/logo.jpeg" alt="Arcanum Logo" width="96" />
      </td>
    </tr>
  </table>
</div>

<h1 align="center">Arcanum - eBook Reader</h1>

<div align="center">
  <table width="85%">
    <tr>
      <td align="left">
        <strong>One Android reader for every ebook, document and comic you own.</strong><br />
        EPUB, MOBI/AZW3, PDF, DOCX, CBZ/CBR and 20 file formats in total—with a custom pagination engine, 26 handcrafted themes, 10 bundled fonts, and built-in OPDS catalogs.
      </td>
    </tr>
  </table>
</div>

<p align="center">
  <code>Android</code> · <code>Offline-first</code> · <code>Built with React Native</code> · <code>No Ads</code>
</p>

<div align="center">
  <table width="100%">
    <tr>
      <td align="center" width="25%"><img src="screenshots/1.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/2.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/3.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/4.jpeg" width="100%" /></td>
    </tr>
    <tr>
      <td align="center" width="25%"><img src="screenshots/5.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/6.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/7.jpeg" width="100%" /></td>
      <td align="center" width="25%"><img src="screenshots/8.jpeg" width="100%" /></td>
    </tr>
  </table>
</div>

## Why Arcanum

- **Everything in one place.** Ebooks, documents, plain text, Markdown, HTML and comics open in the same app with the same controls.
- **Pages the way the publisher designed them.** The pagination engine follows each book's own CSS, so chapter starts, images and page breaks stay intact.
- **You never lose your place.** Reflow-proof reading positions and bookmarks stay accurate as character offsets, even after you change font size or rotate the phone.
- **Made to be adjusted.** Themes, fonts, text size, page-turn style, reading direction and an adjustable warm night filter are all one tap away in a live-preview sheet.
- **Private and uncluttered.** No ads, no account required, and your books stay on your device.

## Download

Grab the latest APK from the [Releases page](../../releases/tag/Release).

1. Download the `.apk` file on your Android phone.
2. Open it and allow installs from your browser or file manager when Android asks.
3. Open Arcanum and add a book.

## Supported formats

| Type | Formats |
|---|---|
| Ebooks | EPUB, MOBI, AZW, AZW3, PRC, FB2 (and `.fb2.zip`) |
| Documents | PDF, DOCX, ODT, RTF, MD (Markdown), TXT, HTML, HTM, HTMLZ |
| Comics | CBZ, CBR (with ComicInfo metadata) |
| Archives | ZIP, RAR |

- **MOBI KF8 support.** Files that bundle both the old and the new (KF8) layout are handled so publisher styling and centering come through.
- **Smart import.** Pick multiple files at once or open directly from other apps. Byte-level file detection even recognizes extensionless files (such as books saved from messaging apps).

## Reading

- **Paginated or scrolling.** Choose between paginated horizontal swipe or continuous vertical scroll.
- **Left-to-right or right-to-left (RTL).** Read manga, Arabic, and other right-to-left material in the right direction; the reader toolbar mirrors itself to match.
- **Pinch-to-zoom and double-tap zoom** across reflowable books, PDFs, and comics.
- **Exact position memory.** Your place is stored as a reflow-proof character offset, not a rough percentage, and is re-anchored after rotation or text changes.
- **Table of contents, footnotes and internal links** that work across formats, including MOBI, with a back button that returns you to where you were.
- **Interactive progress scrubber** with bookmark markers along the track. Drag to seek with a live tooltip; nearby bookmarks merge into one marker so the bar stays readable.
- **Live-preview Aa sheet** over the open page to tune theme, font, font size (XS–XXL), and the adjustable warm night filter (Light, Medium, Strong) without leaving your chapter.
- **Comfort controls.** Tap to hide the toolbar, keep the screen awake while reading, and toggle optional haptic feedback.

## Appearance

- **26 handcrafted themes** with live preview before you apply—from Arcanum Light, Daylight, Sepia, and Newspaper to Midnight, True Black, E-Ink, Sakura, Japanese Ink, Mahogany, and Neon Tokyo.
- **Independent page themes** so your book page can match the app or stay in its own dedicated light or dark mode.
- **10 bundled fonts** across Serif, Sans, Mono, and Accessible families: Literata, Source Serif 4, Newsreader, Lora, Merriweather, Bitter, Inter, JetBrains Mono, Atkinson Hyperlegible, and Lexend.
- **Font size scale (XS–XXL)** with a live size label and preview card.
- **Themed dialogs** instead of stock Android alerts.

## Library, storage and catalogs

- **Grid and list views** with search by title or author, and filters by reading status (Reading, Unread, Finished) or format chips.
- **Sort by** recently added, recently read, title or author, and set your default order.
- **Metadata editing.** Edit book title, author, series, and description directly, or re-fetch metadata from the source file.
- **Built-in OPDS catalogs.** Browse and download straight from Project Gutenberg, Standard Ebooks, Feedbooks, Textos.info, and unglue.it—or add your own custom OPDS 1.x / 2.0 servers with search, language filters, and Basic Auth support.
- **Storage overview and cache control.** Track space used by books and covers, and clear per-format caches cleanly with size readouts (automatic caps for extracted comic pages at 800 MB, EPUB at 700 MB, and MOBI/AZW3 at 500 MB).
- **"Open with" support.** Tap an ebook file in any Android file manager to open it directly in Arcanum.
- **Smooth cover transition** from your library into the reader, with a floating pill-shaped toolbar.

## Support & Feedback

- **Bug reports and format requests** are welcome: open an [issue](../../issues) and include the book format and what happened.
- **Tip Jar.** Optional in-app Tip Jar if you want to support ongoing development.

## About the project

Arcanum is a solo project, designed and built end to end by [Ulaş Şahin](https://github.com/ulassahin-ist), an independent developer in Istanbul. The source is private, and I'm happy to walk through the code and architecture on request. This repository hosts releases, screenshots and issue tracking.
