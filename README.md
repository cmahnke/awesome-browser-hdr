# Awesome HDR in the Browser [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome tools, issues, resources and other awesomeness. Inspired by [awesome-python](https://github.com/vinta/awesome-python), [awesome-bigdata](https://github.com/oxnr/awesome-bigdata) & [awesome](https://github.com/sindresorhus/awesome) itself.

Your [contributions](./contributing.md) are always welcome!

The list is about displaying [HDR](https://en.wikipedia.org/wiki/High_dynamic_range) contents in a browser, currently leaning heavily towards images. HDR video might be added later. This is only a list, it doesn't contain an introduction. A great good starting point on the topic is the [HDR page by Greg Benz](https://gregbenzphotography.com/hdr/).

## Contents

- [Glossary](#glossary)
- [Formats](#formats)
- [Tools](#tools)
- [Browser and JavaScript libraries](#browser-and-javascript-libraries)
- [Showcases and examples](#showcases-and-examples)
- [Blog articles](#blog-articles)
- [Resources](#resources)

## Glossary

- [HDR](https://en.wikipedia.org/wiki/High-dynamic-range_imaging) - High dynamic range describes content with a dynamic range beyond [standard dynamic range](https://en.wikipedia.org/wiki/Standard-dynamic-range_video) video, using the headroom above the SDR reference white.
- [Gain map](https://en.wikipedia.org/wiki/Ultra_HDR) - A secondary image embedded in an otherwise regular file, encoding how much to brighten each pixel of the SDR base image to produce the HDR rendition. Files carry either the **legacy Adobe XMP** metadata (`hdrgm:` namespace, as used by Ultra HDR v1.0) or the binary metadata defined by **ISO 21496-1:2025** ([standard](https://www.iso.org/standard/86775.html), branded "Adaptive HDR" by Apple). Readers support either or both flavors, which is a common reason why tooling accepts older files but fails on newer ISO encoded ones (and vice versa).
- [WCG](https://en.wikipedia.org/wiki/Gamut) - Wide color gamut describes color spaces beyond [sRGB](https://en.wikipedia.org/wiki/SRGB), like [Display P3](https://en.wikipedia.org/wiki/DCI-P3) or [Rec. 2020](https://en.wikipedia.org/wiki/Rec._2020). WCG is not HDR, but the two usually come together.
- [Transfer functions](https://en.wikipedia.org/wiki/Rec._2100) - The mapping of signal values to display brightness: [PQ](https://en.wikipedia.org/wiki/Perceptual_quantizer) (SMPTE ST 2084) and [HLG](https://en.wikipedia.org/wiki/Hybrid_log%E2%80%93gamma) are defined for HDR in Rec. 2100, while SDR uses the sRGB gamma curve.

## Formats

There are more HDR image formats (like [OpenEXR](https://openexr.com/en/latest/), [JPEG XR](https://jpeg.org/jpegxr/), [JPEG XT](https://jpeg.org/jpegxt/)), this list only contains those that are supported by current browsers.

### Images

- [Ultra HDR](https://developer.android.com/media/platform/hdr-image-format) - JPEG with an embedded gain map, now standardized as [ISO 21496-1:2025](https://www.iso.org/standard/86775.html).
  - [Gain map specification](https://helpx.adobe.com/camera-raw/desktop/hdr-and-advanced-output/gain-map.html) - The original Adobe specification.
- [AVIF (HDR)](https://en.wikipedia.org/wiki/AVIF) - Supports [gain maps](https://aomedia.org/blog%20posts/Libavif-Improves-Support-for-HDR-Imagery) since libavif 1.2.0, allowing backwards compatible SDR/HDR images.
- [JPEG XL](https://jpeg.org/jpegxl/)
- [PNG](https://github.com/w3c/ColorWeb-CG/blob/main/hdr-in-png-requirements.md) - With HDR support.

### Video

Several video formats support HDR videos, sites like YouTube usually support some or all of the above, see also [Wikipedia on HDR video / television](https://en.wikipedia.org/wiki/High-dynamic-range_television).

#### Container formats

These container formats require metadata for HDR.

- MKV
- MOV/QuickTime
- MP4

#### Codecs

These formats support HDR video content, there are others as well, but those usually have very limited browser support, if at all.

- AV1
- HEVC/H.265
- VP9 Profile 2

### 3D

#### WebGPU

- [WebGPU Extended Range Brightness](https://github.com/ccameron-chromium/webgpu-hdr/blob/main/EXPLAINER.md) - Supported without a flag since Chrome 129, see the [Chrome 129 WebGPU announcement](https://developer.chrome.com/blog/new-in-webgpu-129/).

#### WebGL

- [WebGL Extended Range Brightness](https://github.com/ccameron-chromium/webgl-hdr)

### Browser support

Since browsers change rapidly this list might be outdated soon, the statements below are based on the [MDN browser compatibility data](https://github.com/mdn/browser-compat-data), see the linked pages for the details. The CSS property [`dynamic-range-limit`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/dynamic-range-limit) (see [Can I use](https://caniuse.com/mdn-css_properties_dynamic-range-limit)) is a good indicator for current HDR image support, there is also an effort to [add this data to CanIUse](https://github.com/Fyrd/caniuse/issues/6759).

- [Chrome](https://www.google.com/chrome/) / [Edge](https://www.microsoft.com/en-us/edge) - Ultra HDR JPEG and HDR AVIF enabled by default, HDR video, [WebGPU HDR canvas](https://developer.mozilla.org/en-US/docs/Web/API/GPUCanvasContext/configure) (tone mapping in `extended` mode), [Float16 image data](https://developer.mozilla.org/en-US/docs/Web/API/ImageData/pixelFormat) (the `rgba-float16` pixel format, based on [`Float16Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Float16Array)), `dynamic-range-limit` since Chrome 136.
- [Safari](https://www.apple.com/safari/) - HDR images (gain map JPEG, AVIF, JPEG XL) and `dynamic-range-limit` since Safari 26, HDR video since Safari 14, see the [WebKit announcement](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/).
- [Firefox](https://www.mozilla.org/firefox/) - HDR video since Firefox 153, HDR images are not supported yet.
- Other Chromium based browsers like [Brave](https://brave.com/), [Opera](https://www.opera.com/) or [Vivaldi](https://vivaldi.com/) follow Chrome's support.

## Tools

The focus is (currently) on libraries and command line tools, but graphic programs are also included.

### Browser apps

- [OpenHDR Viewer](https://viewer.openhdr.org/) - Browser based HDR viewer.
- [HDRView](https://github.com/wkjarosz/hdrview) - Research oriented image viewer for examining and comparing HDR images, also [runs in the browser](https://github.com/wkjarosz/hdrview#readme) - supports UltraHDR, gain map JPEG (ISO 21496-1, Adobe, Apple flavors), HDR PNG, JPEG XL and AVIF.
- [Lumina HDR](https://github.com/ventus34/lumina-hdr) - Client side web application for viewing, calibrating, tone mapping and batch converting HDR screenshots and images (JXR, AVIF, EXR, Radiance HDR).
- [UltraHDR Studio](https://enter-tainer.github.io/libultrahdr-rs/) - Encode UltraHDR JPEGs or motion photos directly in the browser (WebAssembly build of `libultrahdr-rs`).
- [Gainmap Creator](https://gainmap-creator.monogrid.com/) - Online encoder converting `.hdr` and `.exr` files into gain maps.
- [gainmaps.com](https://www.gainmaps.com/convert) - Browser based ISO 21496-1 / Ultra HDR JPEG converter, [open source](https://github.com/kirkstrobeck/gainmaps), also available as CLI.
- [PureJsImage HDR Surgery](https://purejsimage.com/hdr-surgery/) - Inspect the base image and gain map in an Ultra HDR JPEG, resize both and check the re-encoded file in the browser.

### Desktop graphic programs

- [Image Tool+](https://d1v1b.com/en/products/image-tool) - macOS app for batch converting images (HEIC, PNG, JPG, GIF, etc.) to WebP, AVIF, JPEG XL and more while preserving HDR, gain-map and wide-gamut information. All processing is done locally. ([App Store](https://apps.apple.com/app/id1524216218))

### Open source image tools

The state of HDR and UltraHDR support in common open source image processing tools:

- [`libultrahdr`](https://github.com/google/libultrahdr) - Google's reference implementation for encoding and decoding Ultra HDR images, used by most of the tools below.
  - [`libultrahdr` and Python](https://github.com/albertz/playground/blob/master/ultrahdr.py)
    - [demo](https://github.com/albertz/playground/wiki/HDR-demo) - by [Albert Zeyer](https://github.com/albertz).
- [ImageMagick](https://imagemagick.org/) - Read and write support for the `UHDR` format via the `libultrahdr` delegate library, see the [format list](https://imagemagick.org/formats/) and the [feature request](https://github.com/ImageMagick/ImageMagick/issues/6377) for the history.
- [libvips](https://www.libvips.org/) - UltraHDR load and save via `libultrahdr` since 8.18, see the [UltraHDR documentation](https://www.libvips.org/API/8.18/uhdr.html) and the [feature request](https://github.com/libvips/libvips/issues/3799) - [`sharp`](https://sharp.pixelplumbing.com/), which is based on libvips, inherits this support.
- [Pillow](https://python-pillow.org/) - Opens UltraHDR JPEGs (detected as `MPO`) since 10.4.0, but drops the gain map when saving, see the [feature request](https://github.com/python-pillow/Pillow/issues/8036).
- [GD / libgd](https://libgd.github.io/) - The development branch adds UltraHDR (via `libuhdr`) and JPEG XL (via `libjxl`) on top of the existing (SDR only) AVIF support, see the [README](https://github.com/libgd/libgd#supported-image-formats).
- [`tev`](https://github.com/Tom94/tev) - HDR image inspector with UltraHDR support since March 2025, see the [feature request](https://github.com/Tom94/tev/issues/226).
- [`ffmpeg`](https://ffmpeg.org/) - No support for gain map JPEGs yet, see the [feature request](https://trac.ffmpeg.org/ticket/10974).

### Apple HDR

- [Applying Apple HDR effect to your photos](https://developer.apple.com/documentation/appkit/images_and_pdf/applying_apple_hdr_effect_to_your_photos)
- [AppleJPEGGainMap](https://github.com/grapeot/AppleJPEGGainMap)

### Issues / feature requests for important tools

The first step to foster the adoption of HDR in the browser is to improve tooling. Several projects already have requests to improve support for UltraHDR JPEGs, resolved requests are linked in the [open source image tools](#open-source-image-tools) section.

- [HDRImageViewer](https://github.com/13thsymphony/HDRImageViewer/issues/66)
- [Python Pillow](https://github.com/python-pillow/Pillow/issues/8036)
- [`ffmpeg`](https://trac.ffmpeg.org/ticket/10974)
- [memories](https://github.com/pulsejet/memories/issues/1110)
- [`libjxl`](https://github.com/libjxl/libjxl/issues/2685)
- [mpv](https://github.com/mpv-player/mpv/issues/18072) - ISO 21496-1 / Ultra HDR gain map rendering, also blocked on `ffmpeg` and libplacebo.

## Browser and JavaScript libraries

Note: Some JavaScript libraries are also listed in the *tools* section.

- [`gainmap-js`](https://github.com/MONOGRID/gainmap-js) - A JavaScript (TypeScript) encoder/decoder implementation of Adobe's Gainmap Technology for storing HDR images using an SDR image + a gainmap, includes a WebGPU based decoder, designed for [three.js](https://threejs.org/).
- [three.js `UltraHDRLoader`](https://threejs.org/docs/pages/UltraHDRLoader.html) - Built-in three.js addon for loading Ultra HDR images, supports ISO 21496-1 and legacy XMP metadata.
- [`hdrify`](https://github.com/bhouston/hdrify) - Read and write HDR (Radiance), EXR and UltraHDR JPEGs (gain maps) in pure TypeScript, works in browsers and Node.js, includes tone mappers.
- [`exrs`](https://github.com/johannesvollmer/exrs) - WebAssembly bindings for reading and writing OpenEXR files in the browser and Node.js.
- [`hdr-canvas`](https://github.com/cmahnke/hdr-canvas/) - by the author of this list: A JavaScript library for handling HDR in a `canvas` element and HDR detection.
- [`libultrahdr-wasm`](https://github.com/MONOGRID/libultrahdr-wasm) - WebAssembly build of `libultrahdr`.
- [`ultrahdr-js`](https://github.com/mjurczyk/ultrahdr-js) - A Node implementation for UltraHDR.

### Other languages

- Rust: [`ultrahdr-rs`](https://crates.io/crates/ultrahdr-rs) - Pure Rust Ultra HDR encoder/decoder, [`zenjpeg`](https://crates.io/crates/zenjpeg) - JPEG codec with UltraHDR gain map support.
- Python: [`pyultrahdr`](https://pypi.org/project/pyultrahdr/) - Pure Python SDR to Ultra HDR JPEG converter, no `libultrahdr` required.

## Showcases and examples

- [JPEG XL HDR test page](https://jpegxl.info/resources/hdr-test-page.html) - Test images in JXL, PNG, JPEG and AVIF with different transfer functions.
- [wide-gamut.com image HDR test](https://www.wide-gamut.com/test/image-hdr) - Side by side comparison of SDR and HDR AVIF images.
- [HDR demo gallery by Greg Benz](https://lightroom.adobe.com/shares/113ab046f0d04b40aa7f8e10285961a7) - Gain map JPEG gallery.
- [ICS Media HDR gallery demo](https://ics-creative.github.io/251022_hdr_photo_gallery/) - Photo gallery demo using `dynamic-range-limit`, [source code](https://github.com/ics-creative/251022_hdr_photo_gallery) included, see also the [SDR / HDR comparison demo](https://ics-creative.github.io/251027_hdr_image/).
- [Wide Dynamic Range demo](https://github.com/ardov/hdr-web) - Demo of HDR colors in CSS.
- [HDRify online demo](https://hdrify.ben3d.ca/) - Viewer and converter for HDR, EXR and UltraHDR images, running in the browser.
- [JPEG Gain Map test photos](https://people.csail.mit.edu/ericchan/hdr/jpeg-gain-map-adobe.html)
- [Avif HDR diagnostic page](https://alexfry.github.io/ACES_ODT_Candidates_Examples/diagnostic.html)

## Blog articles

- [WebKit: News from WWDC25](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/) - Announcement of HDR images and `dynamic-range-limit` in Safari 26.
- [WebKit: Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/) - HDR images on the web in the Safari 26 release.
- [WebKit: Features for Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/) - Improved decoding and rendering of HDR images with gain maps.
- [Chrome for Developers: What's New in WebGPU (Chrome 129)](https://developer.chrome.com/blog/new-in-webgpu-129/) - HDR support with the canvas tone mapping mode.
- [ICS Media: HDR on the web](https://ics.media/en/entry/251024/) - Overview of HDR support in browsers, with demos (2026).
- [Axton: 不止更亮 (Not just brighter): Using HDR in the Web](https://flyhigher.top/develop/2693.html) - Deep dive into HDR images in browsers, covering gain map JPEG metadata (legacy UltraHDR XMP vs ISO 21496-1), `dynamic-range-limit`, HDR colors and HDR canvas (2025, Chinese).

## Resources

The specifications and technical documentations are linked in the first sections on file formats.

### Documentation

- [HDR and Wide Gamut Color on the Web](https://w3c.github.io/ColorWeb-CG/) - Whitepaper by the [W3C ColorWeb Community Group](https://github.com/w3c/ColorWeb-CG).
- [MDN: `dynamic-range` media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/dynamic-range) - Media query to detect HDR capable output devices.

### Examples
- [Greg Benz gain maps in Adobe Camera Raw](https://gregbenzphotography.com/hdr-photos/jpg-hdr-gain-maps-in-adobe-camera-raw/)

### Other HDR **awesome** lists

- [awesome-colour](https://github.com/colour-science/awesome-colour) - A curated list of colour science resources.

Mostly outdated / unmaintained:

- [Awesome-Deep-HDR](https://github.com/vinthony/awesome-deep-hdr) - A collection of deep learning based methods for HDR image synthesis.
- [Awesome-HDR](https://github.com/ytZhang99/Awesome-HDR) - Collect High Dynamic Range Imaging (especially for Multi-exposure Fusion and High Dynamic Range Imaging) Related Papers and Codes.
- [Awesome HDR Deghosting](https://github.com/liuzhen03/awesome-hdr-deghosting) - A curated list of multi-frame HDR deghosting resources.
- [awesome-hdr-imaging](https://github.com/Jonashwang/awesome-hdr-imaging) - A collection of methods for high dynamic range imaging High dynamic range imaging is an important topic on image processing, especially in mobile photography.
