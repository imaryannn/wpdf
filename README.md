# WPDF

WPDF is a browser-based workspace for merging, splitting, converting, and editing PDFs. Choose a tool, drop in your files or use the file picker, then download the result.

[Open WPDF](https://imaryannn.github.io/wpdf/)

## Tools

| Tool | What it does |
| --- | --- |
| Merge PDFs | Combine PDFs in a custom order. Drag files or use the arrow buttons to reorder them before merging. |
| Split PDF | Enter page ranges such as `1-3, 5, 7-10`, or save every page separately. When extracting every page of a PDF with six or more pages, the files are packaged in a ZIP. |
| Compress PDF | Save an optimized copy. The change in file size depends on the source PDF. |
| Images to PDF | Arrange JPG or PNG images and save them as one PDF. Choose the paper size and orientation. |
| PDF to images | Select pages from thumbnail previews and download them as a ZIP of PNG or JPEG images. |
| Docs to PDF | Create a text-based PDF with your choice of page size, orientation, and margins. TXT works directly and HTML is reduced to text. RTF may retain formatting codes as text. DOCX and PPTX conversion is experimental and may fail. |
| Protect PDF | Add a password or remove one you know. This tool rebuilds pages as images, so text selection and search are lost in the output. |
| Watermark PDF | Add a text or JPG/PNG watermark. Set its position, opacity, rotation, and page range, and preview the result on the first page. |

The workspace uses a sidebar on desktop and a scrollable tool bar on small screens. WPDF starts with your system theme and remembers the theme you select.

## Privacy

Files and passwords are processed in your browser. WPDF loads its third-party libraries, fonts, and icons from external CDNs, so an internet connection is needed to load those resources.

## Run locally

You’ll need Python 3 and a modern browser. WPDF uses plain HTML, CSS, and JavaScript and requires no build step.

```sh
git clone https://github.com/imaryannn/wpdf.git
cd wpdf
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000) in your browser.

- `index.html` contains the workspace and tool forms.
- `styles.css` defines the layout, components, and light and dark themes.
- `script.js` handles tool interactions and file processing using PDF-lib, PDF.js, jsPDF, JSZip, SortableJS, and download.js.

Report bugs or suggest improvements in [GitHub Issues](https://github.com/imaryannn/wpdf/issues).
