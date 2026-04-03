# Higginbotham Logo Kit - Claude Reference Document

This document contains the SVG source code for all Higginbotham logo variants, plus instructions for how Claude should use them when generating documents, web pages, PDFs, and presentations.

---

## Logo Usage Instructions

### File Selection Rules

| Context | Background | Use This Logo |
|---------|------------|---------------|
| Headers, letterheads, horizontal layouts | Light/White | Standard Navy |
| Headers, letterheads, horizontal layouts | Dark | Standard White |
| Title slides, cover pages, stacked layouts | Light/White | Vertical Navy |
| Title slides, cover pages, stacked layouts | Dark | Vertical White |
| Small icons, favicons, compact spaces | Light/White | Monogram Navy |
| Small icons, favicons, compact spaces | Dark | Monogram White |

### Aspect Ratios
- **Standard (horizontal):** ~5.86:1 (2016 x 344) - best for wide headers
- **Vertical (stacked):** ~16:9 canvas (2560 x 1440) - logo centered within
- **Monogram:** ~1.025:1 (1476 x 1440) - nearly square

### Brand Colors
- **Higginbotham Navy:** #0b3255
- **Accent Blue:** #5596E1
- **White logos:** #ffffff fill on dark backgrounds

### For HTML / Web Pages
- Embed SVG inline or use an `<img>` tag
- Set width via CSS; let height auto-scale (preserve aspect ratio)
- Standard logo works well at 200-300px wide for page headers
- Do NOT add a background color to the logo container unless the design requires it

### For PDFs (reportlab, fpdf2, weasyprint, etc.)
- Write the SVG source code to a temp .svg file, then convert to PNG using cairosvg before embedding
- Explicitly set a white (or appropriate) background during conversion
- Do NOT let the PDF library handle SVG-to-raster conversion implicitly (it often renders transparency as black)
- Example conversion:
```python
from cairosvg import svg2png
svg2png(url="logo.svg", write_to="logo.png", output_width=600, background_color="white")
```

### For PPTX / DOCX
- Convert SVG to PNG first (same cairosvg approach as above), then embed the PNG
- python-pptx and python-docx do not natively support SVG

### Important Notes
- The Standard and Vertical navy logos use slightly different navy hex values in the source files (#0b3255 vs #153a61). The canonical brand navy is #0b3255.
- The Monogram SVGs contain ICC color profile metadata (icc-color references). These can be safely ignored; the hex fill value is what matters.
- All SVGs are true vector (no embedded raster images), so they scale cleanly to any size.

---

## SVG Source Code

Below is the complete SVG source for each logo variant. When Claude needs to use a logo, it should write the appropriate SVG code below to a temporary file and convert/embed as described above.


### Higginbotham Logo - Standard Navy Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="2016"
   height="344.20267"
   viewBox="0 0 2016 344.20267"
   sodipodi:docname="Higginbotham Logo - Standard Navy Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="sRGB IEC61966-2.1"
       name="sRGB IEC61966-2.1"
       xlink:href="data:application/vnd.iccprofile;base64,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"
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-144.74781,-233.41061)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-172.00251,-59.704799)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-172.00251,-186.7197)"
         id="path6" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath8">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-357.56541,-185.3407)"
         id="path8" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath10">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         id="path10" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath12">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-575.29061,-115.5612)"
         id="path12" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath14">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-673.45172,-115.5612)"
         id="path14" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath16">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         id="path16" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath18">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-782.90042,-72.691402)"
         id="path18" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath20">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-915.15355,-113.84141)"
         id="path20" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath22">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1012.6903,-113.68211)"
         id="path22" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath24">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1056.5412,-94.750605)"
         id="path24" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath26">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1135.911,-72.691402)"
         id="path26" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath28">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1239.5374,-87.871005)"
         id="path28" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath30">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1322.5125,-72.691402)"
         id="path30" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath32">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1440.8898,-170.9435)"
         id="path32" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath34">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1459.1067,-171.36491)"
         id="path34" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="2016"
       height="344.20267"
       margin="23.6632 44.560001 23.662666 44.558933"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -57.53,0 -104.335,-46.804 -104.335,-104.335 0,-57.53 46.805,-104.334 104.335,-104.334 57.53,0 104.334,46.804 104.334,104.334 C 104.334,-46.804 57.53,0 0,0 m 0,-215.663 c -61.387,0 -111.329,49.942 -111.329,111.328 0,61.387 49.942,111.329 111.329,111.329 61.387,0 111.328,-49.942 111.328,-111.329 0,-61.386 -49.941,-111.328 -111.328,-111.328"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,192.99707,32.988533)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 19.101,14.334 V 64.712 L 0,50.42 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,229.33667,264.59627)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -47.941 h -42.603 l -18.94,-14.263 v 47.87 L -42.603,0 h -38.041 v -127.015 l 19.101,14.334 v 50.353 h 80.644 v 47.994 L 38.042,0 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,229.33667,95.243067)"
       clip-path="url(#clipPath6)" />
    <path
       id="path7"
       d="M 0,0 H 25.505 V -44.821 H 73.229 V 0 H 98.734 V -112.68 H 73.229 v 46.584 H 25.505 V -112.68 H 0 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,476.75387,97.081733)"
       clip-path="url(#clipPath8)" />
    <path
       id="path9"
       d="m 476.696,153.736 h 23.785 V 72.691 h -23.785 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,344.20267)"
       clip-path="url(#clipPath10)" />
    <path
       id="path11"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.732,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.939,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,767.05413,190.12107)"
       clip-path="url(#clipPath12)" />
    <path
       id="path13"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.719,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.938,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,897.9356,190.12107)"
       clip-path="url(#clipPath14)" />
    <path
       id="path15"
       d="m 716.067,153.736 h 23.785 V 72.691 h -23.785 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,344.20267)"
       clip-path="url(#clipPath16)" />
    <path
       id="path17"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.854 c 5.173,7.51 14.09,11.733 24.575,11.733 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.312,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1043.8672,247.2808)"
       clip-path="url(#clipPath18)" />
    <path
       id="path19"
       d="m 0,0 c 0,14.861 -8.128,22.683 -18.613,22.683 -10.804,0 -18.779,-8.287 -18.779,-22.683 0,-15.18 8.447,-23.785 18.779,-23.785 C -8.128,-23.785 0,-15.18 0,0 m -13.3,-42.87 c -11.263,0 -19.556,4.695 -24.245,13.141 V -41.15 H -60.706 V 71.503 h 23.786 v -41.15 c 4.854,7.351 12.829,11.421 23.785,11.421 20.18,0 37.392,-14.396 37.392,-41.774 0,-28.009 -17.365,-42.87 -37.557,-42.87"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1220.2047,192.41413)"
       clip-path="url(#clipPath20)" />
    <path
       id="path21"
       d="m 0,0 c 0,13.613 -7.988,22.69 -19.568,22.69 -11.734,0 -19.556,-9.077 -19.556,-22.69 0,-14.237 7.988,-23.467 19.556,-23.467 C -7.822,-23.467 0,-14.39 0,0 m -63.534,0 c 0,25.817 19.874,42.093 43.966,42.093 24.256,0 43.965,-16.116 43.965,-42.093 0,-26.13 -19.556,-42.87 -43.965,-42.87 -24.563,0 -43.966,16.588 -43.966,42.87"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1350.2537,192.62653)"
       clip-path="url(#clipPath22)" />
    <path
       id="path23"
       d="M 0,0 V 41.621 H -13.135 V 58.986 H 0 V 79.172 H 23.314 V 58.986 H 41.316 V 41.621 H 23.314 V 5.478 c 0,-8.134 2.51,-9.701 8.918,-9.701 h 9.084 V -21.9 C 35.837,-22.218 31.302,-22.218 23.633,-22.218 8.765,-22.218 0,-17.836 0,0"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1408.7215,217.86853)"
       clip-path="url(#clipPath24)" />
    <path
       id="path25"
       d="M 0,0 H -23.786 V 112.653 H 0 V 78.389 72.286 c 5.16,6.727 13.772,10.638 23.785,10.638 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.325,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1514.5479,247.2808)"
       clip-path="url(#clipPath26)" />
    <path
       id="path27"
       d="m 0,0 c 9.542,0 17.517,5.631 17.517,16.893 v 5.478 C -3.911,19.709 -13.148,17.365 -13.148,9.542 -13.148,3.281 -7.517,0 0,0 M 19.237,-5.95 C 13.925,-12.517 5.631,-16.9 -6.102,-16.9 c -15.339,0 -30.041,8.759 -30.041,25.347 0,16.899 13.606,22.842 35.047,26.282 l 18.613,2.975 v 1.095 c 0,8.765 -4.841,12.205 -13.3,12.205 -8.6,0 -13.925,-4.07 -15.326,-11.58 h -22.219 c 2.663,17.683 18.155,28.48 38.64,28.48 21.913,0 35.672,-8.606 35.519,-31.449 L 40.679,2.032 c 0,-2.663 0.152,-7.357 0.624,-17.212 H 19.556 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1652.7165,227.04133)"
       clip-path="url(#clipPath28)" />
    <path
       id="path29"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.542 c 5.02,7.351 13.619,11.421 24.104,11.421 9.542,0 18.932,-3.911 24.41,-13.141 5.312,8.606 15.02,13.141 26.435,13.141 15.963,0 29.888,-8.759 29.888,-31.601 V 0 H 80.261 v 46.94 c 0,10.479 -5.783,15.645 -13.606,15.645 -7.669,0 -14.549,-5.943 -14.549,-18.46 V 0 H 28.321 v 46.94 c 0,10.479 -5.797,15.645 -13.619,15.645 C 7.045,62.585 0,56.795 0,44.125 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1763.35,247.2808)"
       clip-path="url(#clipPath30)" />
    <path
       id="path31"
       d="M 0,0 H -6.982 V 2.979 H 10.473 V 0 H 3.491 V -18.087 H 0 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1921.1864,116.278)"
       clip-path="url(#clipPath32)" />
    <path
       id="path33"
       d="M 0,0 V -18.508 H -3.341 V 2.558 h 5.778 l 5.719,-17.124 5.718,17.124 h 5.597 v -21.066 h -3.34 V 0.09 L 9.841,-18.508 H 6.29 Z"
       style="fill:#0b3255;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1945.4756,115.71613)"
       clip-path="url(#clipPath34)" />
  </g>
</svg>
```


### Higginbotham Logo - Standard White Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="2016"
   height="344.20267"
   viewBox="0 0 2016 344.20267"
   sodipodi:docname="Higginbotham Logo - Standard White Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="sRGB IEC61966-2.1"
       name="sRGB IEC61966-2.1"
       xlink:href="data:application/vnd.iccprofile;base64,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"
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-144.74781,-233.41061)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-172.00251,-59.704799)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-172.00251,-186.7197)"
         id="path6" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath8">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-357.56541,-185.3407)"
         id="path8" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath10">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         id="path10" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath12">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-575.29061,-115.5612)"
         id="path12" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath14">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-673.45172,-115.5612)"
         id="path14" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath16">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         id="path16" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath18">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-782.90042,-72.691402)"
         id="path18" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath20">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-915.15355,-113.84141)"
         id="path20" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath22">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1012.6903,-113.68211)"
         id="path22" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath24">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1056.5412,-94.750605)"
         id="path24" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath26">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1135.911,-72.691402)"
         id="path26" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath28">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1239.5374,-87.871005)"
         id="path28" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath30">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1322.5125,-72.691402)"
         id="path30" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath32">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1440.8898,-170.9435)"
         id="path32" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath34">
      <path
         d="M 0,258.152 H 1511.997 V 0 H 0 Z"
         transform="translate(-1459.1067,-171.36491)"
         id="path34" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="2016"
       height="344.20267"
       margin="23.6632 44.560001 23.662666 44.558933"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -57.53,0 -104.335,-46.804 -104.335,-104.335 0,-57.53 46.805,-104.334 104.335,-104.334 57.53,0 104.334,46.804 104.334,104.334 C 104.334,-46.804 57.53,0 0,0 m 0,-215.663 c -61.387,0 -111.329,49.942 -111.329,111.328 0,61.387 49.942,111.329 111.329,111.329 61.387,0 111.328,-49.942 111.328,-111.329 0,-61.386 -49.941,-111.328 -111.328,-111.328"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,192.99707,32.988533)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 19.101,14.334 V 64.712 L 0,50.42 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,229.33667,264.59627)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -47.941 h -42.603 l -18.94,-14.263 v 47.87 L -42.603,0 h -38.041 v -127.015 l 19.101,14.334 v 50.353 h 80.644 v 47.994 L 38.042,0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,229.33667,95.243067)"
       clip-path="url(#clipPath6)" />
    <path
       id="path7"
       d="M 0,0 H 25.505 V -44.821 H 73.229 V 0 H 98.734 V -112.68 H 73.229 v 46.584 H 25.505 V -112.68 H 0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,476.75387,97.081733)"
       clip-path="url(#clipPath8)" />
    <path
       id="path9"
       d="m 476.696,153.736 h 23.785 V 72.691 h -23.785 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,344.20267)"
       clip-path="url(#clipPath10)" />
    <path
       id="path11"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.732,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.939,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,767.05413,190.12107)"
       clip-path="url(#clipPath12)" />
    <path
       id="path13"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.719,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.938,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,897.9356,190.12107)"
       clip-path="url(#clipPath14)" />
    <path
       id="path15"
       d="m 716.067,153.736 h 23.785 V 72.691 h -23.785 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,344.20267)"
       clip-path="url(#clipPath16)" />
    <path
       id="path17"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.854 c 5.173,7.51 14.09,11.733 24.575,11.733 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.312,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1043.8672,247.2808)"
       clip-path="url(#clipPath18)" />
    <path
       id="path19"
       d="m 0,0 c 0,14.861 -8.128,22.683 -18.613,22.683 -10.804,0 -18.779,-8.287 -18.779,-22.683 0,-15.18 8.447,-23.785 18.779,-23.785 C -8.128,-23.785 0,-15.18 0,0 m -13.3,-42.87 c -11.263,0 -19.556,4.695 -24.245,13.141 V -41.15 H -60.706 V 71.503 h 23.786 v -41.15 c 4.854,7.351 12.829,11.421 23.785,11.421 20.18,0 37.392,-14.396 37.392,-41.774 0,-28.009 -17.365,-42.87 -37.557,-42.87"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1220.2047,192.41413)"
       clip-path="url(#clipPath20)" />
    <path
       id="path21"
       d="m 0,0 c 0,13.613 -7.988,22.69 -19.568,22.69 -11.734,0 -19.556,-9.077 -19.556,-22.69 0,-14.237 7.988,-23.467 19.556,-23.467 C -7.822,-23.467 0,-14.39 0,0 m -63.534,0 c 0,25.817 19.874,42.093 43.966,42.093 24.256,0 43.965,-16.116 43.965,-42.093 0,-26.13 -19.556,-42.87 -43.965,-42.87 -24.563,0 -43.966,16.588 -43.966,42.87"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1350.2537,192.62653)"
       clip-path="url(#clipPath22)" />
    <path
       id="path23"
       d="M 0,0 V 41.621 H -13.135 V 58.986 H 0 V 79.172 H 23.314 V 58.986 H 41.316 V 41.621 H 23.314 V 5.478 c 0,-8.134 2.51,-9.701 8.918,-9.701 h 9.084 V -21.9 C 35.837,-22.218 31.302,-22.218 23.633,-22.218 8.765,-22.218 0,-17.836 0,0"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1408.7215,217.86853)"
       clip-path="url(#clipPath24)" />
    <path
       id="path25"
       d="M 0,0 H -23.786 V 112.653 H 0 V 78.389 72.286 c 5.16,6.727 13.772,10.638 23.785,10.638 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.325,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1514.5479,247.2808)"
       clip-path="url(#clipPath26)" />
    <path
       id="path27"
       d="m 0,0 c 9.542,0 17.517,5.631 17.517,16.893 v 5.478 C -3.911,19.709 -13.148,17.365 -13.148,9.542 -13.148,3.281 -7.517,0 0,0 M 19.237,-5.95 C 13.925,-12.517 5.631,-16.9 -6.102,-16.9 c -15.339,0 -30.041,8.759 -30.041,25.347 0,16.899 13.606,22.842 35.047,26.282 l 18.613,2.975 v 1.095 c 0,8.765 -4.841,12.205 -13.3,12.205 -8.6,0 -13.925,-4.07 -15.326,-11.58 h -22.219 c 2.663,17.683 18.155,28.48 38.64,28.48 21.913,0 35.672,-8.606 35.519,-31.449 L 40.679,2.032 c 0,-2.663 0.152,-7.357 0.624,-17.212 H 19.556 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1652.7165,227.04133)"
       clip-path="url(#clipPath28)" />
    <path
       id="path29"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.542 c 5.02,7.351 13.619,11.421 24.104,11.421 9.542,0 18.932,-3.911 24.41,-13.141 5.312,8.606 15.02,13.141 26.435,13.141 15.963,0 29.888,-8.759 29.888,-31.601 V 0 H 80.261 v 46.94 c 0,10.479 -5.783,15.645 -13.606,15.645 -7.669,0 -14.549,-5.943 -14.549,-18.46 V 0 H 28.321 v 46.94 c 0,10.479 -5.797,15.645 -13.619,15.645 C 7.045,62.585 0,56.795 0,44.125 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1763.35,247.2808)"
       clip-path="url(#clipPath30)" />
    <path
       id="path31"
       d="M 0,0 H -6.982 V 2.979 H 10.473 V 0 H 3.491 V -18.087 H 0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1921.1864,116.278)"
       clip-path="url(#clipPath32)" />
    <path
       id="path33"
       d="M 0,0 V -18.508 H -3.341 V 2.558 h 5.778 l 5.719,-17.124 5.718,17.124 h 5.597 v -21.066 h -3.34 V 0.09 L 9.841,-18.508 H 6.29 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1945.4756,115.71613)"
       clip-path="url(#clipPath34)" />
  </g>
</svg>
```


### Higginbotham Logo - Vertical Navy Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="2560"
   height="1440"
   viewBox="0 0 2560 1440"
   sodipodi:docname="Higginbotham Logo - Vertical Navy Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="sRGB IEC61966-2.1"
       name="sRGB IEC61966-2.1"
       xlink:href="data:application/vnd.iccprofile;base64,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"
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-951.1714,-825.16772)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-978.4261,-651.46192)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-978.4261,-778.47682)"
         id="path6" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath8">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-416.67411,-528.76492)"
         id="path8" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath10">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         id="path10" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath12">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-634.39942,-458.98551)"
         id="path12" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath14">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-732.56052,-458.98551)"
         id="path14" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath16">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         id="path16" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath18">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-842.00912,-416.11571)"
         id="path18" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath20">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-974.26232,-457.26561)"
         id="path20" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath22">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1071.7992,-457.10641)"
         id="path22" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath24">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1115.6499,-438.17481)"
         id="path24" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath26">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1195.0197,-416.11571)"
         id="path26" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath28">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1298.6461,-431.29531)"
         id="path28" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath30">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1381.6212,-416.11571)"
         id="path30" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath32">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1497.99,-514.36771)"
         id="path32" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath34">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1516.2069,-514.78921)"
         id="path34" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="2560"
       height="1440"
       margin="512.88934 512.4267 330.45065 555.56531"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Guides. Do not print" />
  <g
     id="layer-MC1"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -57.53,0 -104.334,-46.804 -104.334,-104.335 0,-57.53 46.804,-104.334 104.334,-104.334 57.53,0 104.334,46.804 104.334,104.334 C 104.334,-46.804 57.53,0 0,0 m 0,-215.663 c -61.387,0 -111.329,49.942 -111.329,111.328 0,61.387 49.942,111.329 111.329,111.329 61.387,0 111.328,-49.942 111.328,-111.329 0,-61.386 -49.941,-111.328 -111.328,-111.328"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1268.2285,339.7764)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 19.101,14.334 V 64.712 L 0,50.42 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1304.5681,571.38413)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -47.941 h -42.603 l -18.94,-14.263 v 47.87 L -42.603,0 h -38.041 v -127.015 l 19.101,14.334 v 50.353 h 80.644 v 47.994 L 38.042,0 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1304.5681,402.03093)"
       clip-path="url(#clipPath6)" />
    <path
       id="path7"
       d="M 0,0 H 25.505 V -44.821 H 73.229 V 0 H 98.734 V -112.68 H 73.229 v 46.584 H 25.505 V -112.68 H 0 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,555.56547,734.98013)"
       clip-path="url(#clipPath8)" />
    <path
       id="path9"
       d="m 535.805,497.161 h 23.785 v -81.045 h -23.785 z m 0,31.607 h 23.938 v -19.715 h -23.938 z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,1440)"
       clip-path="url(#clipPath10)" />
    <path
       id="path11"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.732,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.939,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,845.86587,828.01933)"
       clip-path="url(#clipPath12)" />
    <path
       id="path13"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.166,0 -17.683,-8.294 -17.683,-21.435 0,-13.925 7.517,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.149 c 1.719,-7.045 7.822,-10.956 17.53,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.422 -23.785,-11.422 -19.556,0 -35.825,14.549 -35.825,40.679 0,25.346 16.893,40.054 36.143,40.054 11.262,0 19.237,-4.535 23.938,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,976.74733,828.01933)"
       clip-path="url(#clipPath14)" />
    <path
       id="path15"
       d="m 775.175,497.161 h 23.785 v -81.045 h -23.785 z m 0,31.607 h 23.938 v -19.715 h -23.938 z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,1440)"
       clip-path="url(#clipPath16)" />
    <path
       id="path17"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.854 c 5.173,7.51 14.09,11.733 24.575,11.733 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.312,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1122.6788,885.17907)"
       clip-path="url(#clipPath18)" />
    <path
       id="path19"
       d="m 0,0 c 0,14.861 -8.128,22.683 -18.613,22.683 -10.804,0 -18.779,-8.287 -18.779,-22.683 0,-15.18 8.447,-23.785 18.779,-23.785 C -8.128,-23.785 0,-15.18 0,0 m -13.3,-42.87 c -11.263,0 -19.556,4.695 -24.245,13.141 V -41.15 H -60.706 V 71.503 h 23.786 v -41.15 c 4.854,7.351 12.829,11.421 23.785,11.421 20.18,0 37.392,-14.396 37.392,-41.774 0,-28.009 -17.365,-42.87 -37.557,-42.87"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1299.0164,830.31253)"
       clip-path="url(#clipPath20)" />
    <path
       id="path21"
       d="m 0,0 c 0,13.613 -7.988,22.69 -19.568,22.69 -11.734,0 -19.556,-9.077 -19.556,-22.69 0,-14.237 7.988,-23.467 19.556,-23.467 C -7.822,-23.467 0,-14.39 0,0 m -63.534,0 c 0,25.817 19.874,42.093 43.966,42.093 24.256,0 43.965,-16.116 43.965,-42.093 0,-26.13 -19.556,-42.87 -43.965,-42.87 -24.563,0 -43.966,16.588 -43.966,42.87"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1429.0655,830.5248)"
       clip-path="url(#clipPath22)" />
    <path
       id="path23"
       d="M 0,0 V 41.621 H -13.135 V 58.986 H 0 V 79.172 H 23.314 V 58.986 H 41.316 V 41.621 H 23.314 V 5.478 c 0,-8.134 2.51,-9.701 8.918,-9.701 h 9.084 V -21.9 C 35.837,-22.218 31.302,-22.218 23.633,-22.218 8.765,-22.218 0,-17.836 0,0"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1487.5332,855.76693)"
       clip-path="url(#clipPath24)" />
    <path
       id="path25"
       d="M 0,0 H -23.786 V 112.653 H 0 V 78.389 72.286 c 5.16,6.727 13.772,10.638 23.785,10.638 17.671,0 29.57,-10.638 29.57,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.325,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1593.3596,885.17907)"
       clip-path="url(#clipPath26)" />
    <path
       id="path27"
       d="m 0,0 c 9.542,0 17.517,5.631 17.517,16.893 v 5.478 C -3.911,19.709 -13.148,17.365 -13.148,9.542 -13.148,3.281 -7.517,0 0,0 M 19.237,-5.95 C 13.925,-12.517 5.631,-16.9 -6.102,-16.9 c -15.339,0 -30.041,8.759 -30.041,25.347 0,16.899 13.606,22.842 35.047,26.282 l 18.613,2.975 v 1.095 c 0,8.766 -4.841,12.205 -13.3,12.205 -8.6,0 -13.925,-4.07 -15.326,-11.58 h -22.219 c 2.663,17.683 18.155,28.48 38.64,28.48 21.913,0 35.672,-8.606 35.519,-31.449 L 40.679,2.032 c 0,-2.663 0.152,-7.357 0.624,-17.212 H 19.556 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1731.5281,864.9396)"
       clip-path="url(#clipPath28)" />
    <path
       id="path29"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.542 c 5.02,7.351 13.619,11.421 24.104,11.421 9.542,0 18.932,-3.911 24.41,-13.141 5.312,8.606 15.02,13.141 26.435,13.141 15.963,0 29.888,-8.759 29.888,-31.601 V 0 H 80.261 v 46.94 c 0,10.479 -5.783,15.645 -13.606,15.645 -7.669,0 -14.549,-5.943 -14.549,-18.46 V 0 H 28.321 v 46.94 c 0,10.479 -5.797,15.645 -13.619,15.645 C 7.045,62.585 0,56.795 0,44.125 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1842.1616,885.17907)"
       clip-path="url(#clipPath30)" />
    <path
       id="path31"
       d="M 0,0 H -6.982 V 2.979 H 10.473 V 0 H 3.491 V -18.087 H 0 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1997.32,754.1764)"
       clip-path="url(#clipPath32)" />
    <path
       id="path33"
       d="M 0,0 V -18.508 H -3.341 V 2.558 h 5.779 l 5.718,-17.124 5.718,17.124 h 5.597 v -21.066 h -3.34 V 0.09 L 9.841,-18.508 H 6.29 Z"
       style="fill:#153a61;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,2021.6092,753.6144)"
       clip-path="url(#clipPath34)" />
  </g>
</svg>
```


### Higginbotham Logo - Vertical White Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="2560"
   height="1440"
   viewBox="0 0 2560 1440"
   sodipodi:docname="Higginbotham Logo - Vertical White Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="sRGB IEC61966-2.1"
       name="sRGB IEC61966-2.1"
       xlink:href="data:application/vnd.iccprofile;base64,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"
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-951.1714,-825.16752)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-978.42632,-651.46192)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-978.42632,-778.47712)"
         id="path6" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath8">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-416.67431,-528.76511)"
         id="path8" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath10">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         id="path10" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath12">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-634.39942,-458.98541)"
         id="path12" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath14">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-732.56052,-458.98541)"
         id="path14" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath16">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         id="path16" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath18">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-842.00935,-416.11571)"
         id="path18" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath20">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-974.26225,-457.26561)"
         id="path20" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath22">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1071.7993,-457.10641)"
         id="path22" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath24">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1115.6499,-438.17481)"
         id="path24" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath26">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1195.0195,-416.11571)"
         id="path26" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath28">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1298.646,-431.29541)"
         id="path28" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath30">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1381.6212,-416.11571)"
         id="path30" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath32">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1497.9897,-514.36771)"
         id="path32" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath34">
      <path
         d="M 0,1080 H 1920 V 0 H 0 Z"
         transform="translate(-1516.207,-514.78912)"
         id="path34" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="2560"
       height="1440"
       margin="512.88934 512.4267 330.45065 555.56531"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Guides. Do not print" />
  <g
     id="layer-MC1"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -57.53,0 -104.334,-46.804 -104.334,-104.334 0,-57.531 46.804,-104.335 104.334,-104.335 57.53,0 104.334,46.804 104.334,104.335 C 104.334,-46.804 57.53,0 0,0 m 0,-215.663 c -61.387,0 -111.329,49.942 -111.329,111.329 0,61.386 49.942,111.329 111.329,111.329 61.387,0 111.328,-49.943 111.328,-111.329 0,-61.387 -49.941,-111.329 -111.328,-111.329"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1268.2285,339.77667)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 19.101,14.333 V 64.712 L 0,50.42 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1304.5684,571.38413)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -47.941 h -42.603 l -18.94,-14.263 v 47.87 L -42.603,0 h -38.042 v -127.015 l 19.102,14.333 v 50.353 h 80.644 v 47.995 L 38.042,0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1304.5684,402.03053)"
       clip-path="url(#clipPath6)" />
    <path
       id="path7"
       d="M 0,0 H 25.505 V -44.821 H 73.229 V 0 H 98.734 V -112.681 H 73.229 v 46.584 H 25.505 v -46.584 H 0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,555.56573,734.97987)"
       clip-path="url(#clipPath8)" />
    <path
       id="path9"
       d="m 535.805,497.161 h 23.785 v -81.045 h -23.785 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,1440)"
       clip-path="url(#clipPath10)" />
    <path
       id="path11"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.167,0 -17.683,-8.293 -17.683,-21.435 0,-13.925 7.516,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.148 c 1.733,-7.044 7.823,-10.956 17.531,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.421 -23.785,-11.421 -19.556,0 -35.825,14.549 -35.825,40.678 0,25.346 16.893,40.055 36.143,40.055 11.262,0 19.237,-4.536 23.938,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,845.86587,828.01947)"
       clip-path="url(#clipPath12)" />
    <path
       id="path13"
       d="m 0,0 c 0,13.46 -7.822,21.435 -17.683,21.435 -10.167,0 -17.683,-8.293 -17.683,-21.435 0,-13.925 7.516,-22.059 17.683,-22.059 C -7.669,-22.059 0,-13.765 0,0 m -16.893,-74.318 c -23.48,0 -37.863,10.797 -40.526,28.008 h 23.148 c 1.72,-7.044 7.823,-10.956 17.531,-10.956 10.013,0 16.587,5.007 16.587,16.275 v 11.734 c -4.701,-7.198 -12.829,-11.421 -23.785,-11.421 -19.556,0 -35.825,14.549 -35.825,40.678 0,25.346 16.893,40.055 36.143,40.055 11.262,0 19.237,-4.536 23.938,-12.517 V 38.175 H 23.467 V -39.43 c 0,-24.091 -17.836,-34.888 -40.36,-34.888"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,976.74733,828.01947)"
       clip-path="url(#clipPath14)" />
    <path
       id="path15"
       d="m 775.175,497.161 h 23.786 v -81.045 h -23.786 z m 0,31.608 h 23.938 v -19.715 h -23.938 z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,0,1440)"
       clip-path="url(#clipPath16)" />
    <path
       id="path17"
       d="M 0,0 H -23.786 V 81.045 H -0.79 V 71.19 c 5.172,7.511 14.09,11.734 24.575,11.734 17.671,0 29.569,-10.638 29.569,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.312,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1122.6791,885.17907)"
       clip-path="url(#clipPath18)" />
    <path
       id="path19"
       d="m 0,0 c 0,14.861 -8.128,22.684 -18.613,22.684 -10.804,0 -18.779,-8.288 -18.779,-22.684 0,-15.18 8.447,-23.786 18.779,-23.786 C -8.128,-23.786 0,-15.18 0,0 m -13.3,-42.87 c -11.262,0 -19.556,4.695 -24.244,13.141 V -41.15 H -60.706 V 71.503 h 23.786 v -41.15 c 4.854,7.351 12.829,11.421 23.785,11.421 20.18,0 37.392,-14.396 37.392,-41.774 0,-28.009 -17.365,-42.87 -37.557,-42.87"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1299.0163,830.31253)"
       clip-path="url(#clipPath20)" />
    <path
       id="path21"
       d="m 0,0 c 0,13.612 -7.988,22.69 -19.569,22.69 -11.733,0 -19.556,-9.078 -19.556,-22.69 0,-14.237 7.988,-23.467 19.556,-23.467 C -7.823,-23.467 0,-14.39 0,0 m -63.534,0 c 0,25.817 19.874,42.093 43.965,42.093 24.257,0 43.965,-16.116 43.965,-42.093 0,-26.13 -19.555,-42.87 -43.965,-42.87 -24.562,0 -43.965,16.587 -43.965,42.87"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1429.0657,830.5248)"
       clip-path="url(#clipPath22)" />
    <path
       id="path23"
       d="M 0,0 V 41.622 H -13.135 V 58.986 H 0 V 79.172 H 23.314 V 58.986 H 41.315 V 41.622 H 23.314 V 5.478 c 0,-8.134 2.51,-9.701 8.918,-9.701 h 9.083 V -21.9 C 35.837,-22.218 31.302,-22.218 23.632,-22.218 8.765,-22.218 0,-17.836 0,0"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1487.5332,855.76693)"
       clip-path="url(#clipPath24)" />
    <path
       id="path25"
       d="M 0,0 H -23.785 V 112.653 H 0 V 78.389 72.286 c 5.16,6.727 13.772,10.638 23.786,10.638 17.67,0 29.569,-10.638 29.569,-32.385 V 0 H 29.569 v 46.316 c 0,10.326 -5.325,16.269 -14.243,16.269 C 7.045,62.585 0,56.482 0,43.182 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1593.3593,885.17907)"
       clip-path="url(#clipPath26)" />
    <path
       id="path27"
       d="m 0,0 c 9.542,0 17.518,5.631 17.518,16.893 v 5.478 C -3.911,19.708 -13.147,17.364 -13.147,9.542 -13.147,3.28 -7.517,0 0,0 m 19.237,-5.95 c -5.312,-6.567 -13.606,-10.949 -25.34,-10.949 -15.338,0 -30.04,8.758 -30.04,25.345 0,16.9 13.606,22.843 35.047,26.283 l 18.614,2.975 v 1.095 c 0,8.765 -4.842,12.205 -13.301,12.205 -8.599,0 -13.925,-4.07 -15.326,-11.581 h -22.219 c 2.663,17.683 18.155,28.481 38.64,28.481 21.913,0 35.672,-8.606 35.52,-31.449 L 40.679,2.032 c 0,-2.663 0.153,-7.357 0.624,-17.212 H 19.556 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1731.528,864.93947)"
       clip-path="url(#clipPath28)" />
    <path
       id="path29"
       d="M 0,0 H -23.785 V 81.045 H -0.79 v -9.542 c 5.02,7.351 13.619,11.421 24.104,11.421 9.542,0 18.932,-3.911 24.41,-13.141 5.313,8.606 15.02,13.141 26.435,13.141 15.964,0 29.888,-8.758 29.888,-31.601 V 0 H 80.262 v 46.94 c 0,10.479 -5.784,15.645 -13.607,15.645 -7.669,0 -14.549,-5.943 -14.549,-18.46 V 0 H 28.321 v 46.94 c 0,10.479 -5.797,15.645 -13.619,15.645 C 7.045,62.585 0,56.794 0,44.125 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1842.1615,885.17907)"
       clip-path="url(#clipPath30)" />
    <path
       id="path31"
       d="M 0,0 H -6.982 V 2.979 H 10.473 V 0 H 3.491 V -18.087 H 0 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,1997.3196,754.1764)"
       clip-path="url(#clipPath32)" />
    <path
       id="path33"
       d="M 0,0 V -18.508 H -3.341 V 2.558 h 5.779 l 5.718,-17.124 5.718,17.124 h 5.597 V -18.508 H 16.13 V 0.09 L 9.841,-18.508 H 6.29 Z"
       style="fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,2021.6093,753.61453)"
       clip-path="url(#clipPath34)" />
  </g>
</svg>
```


### Higginbotham Monogram - Navy Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="1476.4399"
   height="1440"
   viewBox="0 0 1476.4399 1440"
   sodipodi:docname="Higginbotham Monogram - Navy Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="SAMSUNG"
       name="SAMSUNG"
       xlink:href="data:application/vnd.iccprofile;base64,AAAB2GxjbXMEAAAAbW50clJHQiBYWVogB+UAAwAdAA8ANwAkYWNzcEFQUEwAAAAAQVBQTAAAAAAAAAAAAAAAAAAAAAAAAPbWAAEAAAAA0y1sY21zcDe02UcWnjxWBI+aYbPdPQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAKZGVzYwAAAPwAAAAqY3BydAAAASgAAAAjd3RwdAAAAUwAAAAUclhZWgAAAWAAAAAUZ1hZWgAAAXQAAAAUYlhZWgAAAYgAAAAUclRSQwAAAZwAAAAQY2hhZAAAAawAAAAsYlRSQwAAAZwAAAAQZ1RSQwAAAZwAAAAQbWx1YwAAAAAAAAABAAAADAAAAAAAAAAOAAAAHABTAEEATQBTAFUATgBHAAB0ZXh0AAAAAENvcHlyaWdodCBBcHBsZSBJbmMuLCAyMDIxAABYWVogAAAAAAAA92EAAQAAAAF7QlhZWiAAAAAAAABkKQAAMrQAAAIDWFlaIAAAAAAAAGl3AAC6VwAAFB1YWVogAAAAAAAAKTUAABL1AAC9DXBhcmEAAAAAAAAAAAAB9gRzZjMyAAAAAAABGQwAAAqD///oNAAADXsAAP7t///38P//+5QAAAc9AACMiw=="
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-553.66561,-1010.7924)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-676.64782,-226.97333)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-676.64782,-800.10732)"
         id="path6" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="1476.4399"
       height="1440"
       margin="50.196934 68.426666 50.200001 68.417732"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Guides. Do not print" />
  <g
     id="layer-MC1"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -259.596,0 -470.792,-211.196 -470.792,-470.792 0,-259.597 211.196,-470.793 470.792,-470.793 259.593,0 470.789,211.196 470.789,470.793 C 470.789,-211.196 259.593,0 0,0 m 0,-973.145 c -276.997,0 -502.352,225.355 -502.352,502.353 0,276.997 225.355,502.352 502.352,502.352 276.997,0 502.349,-225.355 502.349,-502.352 C 502.349,-747.79 276.997,-973.145 0,-973.145"
       style="fill:#153a61 icc-color(SAMSUNG, 0.04299927, 0.19599915, 0.33299255);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,738.2208,92.2768)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 86.192,64.678 V 292.003 L 0,227.514 Z"
       style="fill:#153a61 icc-color(SAMSUNG, 0.04299927, 0.19599915, 0.33299255);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,902.19707,1137.3689)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -216.324 h -192.238 l -85.465,-64.361 V -64.679 L -192.238,0 h -171.657 v -573.134 l 86.192,64.678 v 227.21 H 86.192 V -64.678 L 171.658,0 Z"
       style="fill:#153a61 icc-color(SAMSUNG, 0.04299927, 0.19599915, 0.33299255);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,902.19707,373.19027)"
       clip-path="url(#clipPath6)" />
  </g>
</svg>
```


### Higginbotham Monogram - White Vector

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->

<svg
   version="1.1"
   id="svg1"
   width="1476.4399"
   height="1440"
   viewBox="0 0 1476.4399 1440"
   sodipodi:docname="Higginbotham Monogram - White Vector.ai"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs1">
    <color-profile
       inkscape:label="SAMSUNG"
       name="SAMSUNG"
       xlink:href="data:application/vnd.iccprofile;base64,AAAB2GxjbXMEAAAAbW50clJHQiBYWVogB+UAAwAdAA8ANwAkYWNzcEFQUEwAAAAAQVBQTAAAAAAAAAAAAAAAAAAAAAAAAPbWAAEAAAAA0y1sY21zcDe02UcWnjxWBI+aYbPdPQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAKZGVzYwAAAPwAAAAqY3BydAAAASgAAAAjd3RwdAAAAUwAAAAUclhZWgAAAWAAAAAUZ1hZWgAAAXQAAAAUYlhZWgAAAYgAAAAUclRSQwAAAZwAAAAQY2hhZAAAAawAAAAsYlRSQwAAAZwAAAAQZ1RSQwAAAZwAAAAQbWx1YwAAAAAAAAABAAAADAAAAAAAAAAOAAAAHABTAEEATQBTAFUATgBHAAB0ZXh0AAAAAENvcHlyaWdodCBBcHBsZSBJbmMuLCAyMDIxAABYWVogAAAAAAAA92EAAQAAAAF7QlhZWiAAAAAAAABkKQAAMrQAAAIDWFlaIAAAAAAAAGl3AAC6VwAAFB1YWVogAAAAAAAAKTUAABL1AAC9DXBhcmEAAAAAAAAAAAAB9gRzZjMyAAAAAAABGQwAAAqD///oNAAADXsAAP7t///38P//+5QAAAc9AACMiw=="
       id="color-profile1" />
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath2">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-553.66561,-1010.7924)"
         id="path2" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath4">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-676.64782,-226.97333)"
         id="path4" />
    </clipPath>
    <clipPath
       clipPathUnits="userSpaceOnUse"
       id="clipPath6">
      <path
         d="M 0,1080 H 1107.328 V 0 H 0 Z"
         transform="translate(-676.64782,-800.10732)"
         id="path6" />
    </clipPath>
  </defs>
  <sodipodi:namedview
     id="namedview1"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1">
    <inkscape:page
       x="0"
       y="0"
       inkscape:label="1"
       id="page1"
       width="1476.4399"
       height="1440"
       margin="50.196934 68.426666 50.200001 68.417732"
       bleed="0" />
  </sodipodi:namedview>
  <g
     id="layer-MC0"
     inkscape:groupmode="layer"
     inkscape:label="Guides. Do not print" />
  <g
     id="layer-MC1"
     inkscape:groupmode="layer"
     inkscape:label="Artwork">
    <path
       id="path1"
       d="m 0,0 c -259.596,0 -470.792,-211.196 -470.792,-470.792 0,-259.597 211.196,-470.793 470.792,-470.793 259.593,0 470.789,211.196 470.789,470.793 C 470.789,-211.196 259.593,0 0,0 m 0,-973.145 c -276.997,0 -502.352,225.355 -502.352,502.353 0,276.997 225.355,502.352 502.352,502.352 276.997,0 502.349,-225.355 502.349,-502.352 C 502.349,-747.79 276.997,-973.145 0,-973.145"
       style="fill:#ffffff icc-color(SAMSUNG, 1, 1, 1);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,738.2208,92.2768)"
       clip-path="url(#clipPath2)" />
    <path
       id="path3"
       d="M 0,0 86.192,64.678 V 292.003 L 0,227.514 Z"
       style="fill:#ffffff icc-color(SAMSUNG, 1, 1, 1);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,902.19707,1137.3689)"
       clip-path="url(#clipPath4)" />
    <path
       id="path5"
       d="m 0,0 v -216.324 h -192.238 l -85.465,-64.361 V -64.679 L -192.238,0 h -171.657 v -573.134 l 86.192,64.678 v 227.21 H 86.192 V -64.678 L 171.658,0 Z"
       style="fill:#ffffff icc-color(SAMSUNG, 1, 1, 1);fill-opacity:1;fill-rule:nonzero;stroke:none"
       transform="matrix(1.3333333,0,0,-1.3333333,902.19707,373.19027)"
       clip-path="url(#clipPath6)" />
  </g>
</svg>
```

