# Trim

An image optimiser and cropper that runs entirely in the browser. Drop a file
in, crop it, compress it, download it — the image never leaves the device.

**Live:** https://trim-lake.vercel.app

---

## Why

The quickest way to compress an image is usually to upload it to a stranger's
server. For anything with a face, a document or a client's unreleased work in
it, that is a worse trade than most people realise they are making — and it is
made silently, because the upload is the interface.

Trim does the same job without the upload.

## How it works

**Nothing is uploaded, because there is nothing to upload to.** The file is
read locally, drawn to a `<canvas>`, resized and re-encoded there, and handed
back as an object URL for download. No request leaves the page at any point, so
the guarantee is structural rather than a promise in a privacy policy: there is
no server to send it to.

Drop a file anywhere on the page, or pick one. Crop to a shape, compress, and
export as WebP, JPEG or PNG.

## Running it

```
git clone https://github.com/yusufdiallo1/Trim
open index.html
```

Trim is a single `index.html` — no build step, no dependencies, nothing to
install. It works opened straight off the filesystem, which is also the
strongest way to verify the claim above: pull the network cable and it still
works.

## Built with

HTML, CSS and vanilla JavaScript in one file. Canvas for decoding, resizing and
re-encoding; `URL.createObjectURL` for the download.

---

Built by [Yusuf Diallo](https://yusufcreates.com) · [yusufcreates.com](https://yusufcreates.com)
