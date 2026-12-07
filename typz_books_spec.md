# Basic Spec for Typz-Based Ebooks

## Format Specification

1. Typz-based ebooks are bundled Typst projects parameterized in such a way that they can be compiled by a reading system for different screen sizes and layouts.  
2. An ebook file follows the unofficial .typz format, that is:  
   * It is a zip archive containing a Typst project.  
   * In the root, it includes a typst.toml manifest which has a **\[project\]** section, and inside this section an entrypoint field pointing to the .typ file that is the compilation entry point, relative to the root of the archive.  
3. In addition to the above, the manifest includes a \[tool.typz-ebook\] with the following fields:  
   * **cover-image** (optional): the path to the image that must be used as the book cover in the reading system interface. The path is relative to the root of the archive.  
   * **required-fonts** (optional): a list of font family names that the project needs to compile correctly. It is currently assumed that all the fonts in the list must be available from Google Fonts.  
   * **binding** (optional): “left” or “right”. If absent, it defaults to “left”; “right” is intended for right-to-left scripts.  
4. The Typst code inside the ebook assumes that the following inputs are passed via sys.inputs at compile time:  
   * **ebook-page-height**: e.g. “150mm”. Must be respected for all pages of the document. Wrong height of any page is an error.  
   * **ebook-page-width**: e.g. “90mm”. Must be respected for all pages of the document. Wrong width of any page is an error.  
   * **ebook-base-font-size**: between 7 pt and 14 pt inclusive, e.g. “10pt”. Body text of the book is expected to be in this font size, with heading sizes chosen in whichever way the book designer finds appropriate. The reading system does not check that the font size is respected.  
   * **ebook-color-mode**: “full-color” or “grayscale”. Can be used or ignored by the book designer as they see fit. The reading system does not check how this input is used.  
   * **ebook-layout**: “one-page” or “two-page”. Note that in the two-page layout, ebook-page-width is still the width of a single page, not of two together. This input can be used or ignored by the book designer as they see fit (using it enables e.g. having different running headers on odd and even pages in the two-page layout). For binding \= "left", in the two-page layout the first page of the document is shown alone and on the right, and the subsequent pages in pairs (so that even pages of the document appear on the left and the odd ones on the right); for binding \= "right" it is mirrored. The reading system does not check how this input is used.  
   * **ebook-skip-optional-ornaments**: true or false. This tells the book to omit any ornaments that are not essential for consuming the book. It is up to the designer to decide which, if any, ornaments are optional. Added with future accessibility support in mind. The reading system does not check how this input is used.

## Additional Guidelines For a Simple Reading System

This section is not a part of the format definition per se, but it is helpful as a starting point for a mobile app. Treat these behaviors as reasonable defaults. 

1. Do not expose **ebook-base-font-size** in the settings directly. Instead, let the user choose text size as an integer between 1 and 8, and map to “6 \+ text\_size pt”, resulting in 7pt to 14pt value (e.g. if text size is 2, set **ebook-base-font-size** to “8pt”).  
2. Do not introduce scaling for page height and width; pass to sys.inputs the actual physical dimensions of the page on the screen, or at least reasonable approximations of the actual physical dimensions.  
3. Given the physical screen size, set layout as follows:  
   1. If screen\_width / screen\_height \< 0.9: use one-page layout, ebook-page-height \= screen\_height, ebook-page-width \= min(screen\_width, 0.75 \* screen\_height). If the page is narrower than the screen, center it on a gray background. Pages turned by swiping left and right.  
   2. If screen\_width / screen\_height \>= 0.9 and screen\_height \>= 10.66cm: use two-page layout, ebook-page-height \= screen\_height, ebook-page-width \= min(0.5 \* screen\_width, 0.75 \* screen\_height). Show a thin light-gray divider between the pages. If the two pages together are narrower than the screen, center them on a gray background. Pages turned by swiping left and right.  
   3. If screen\_width / screen\_height \>= 0.9 and screen\_height \< 10.66cm: use one-page layout, ebook-page-width \= min(screen\_width, 8cm), ebook-page-height \= ebook-page-width / 0.75.  If the page is narrower than the screen, center it on a gray background. Pages scrollable in one vertical succession, like a PDF, with small gray gaps between them (as well as before the first page and after the last page).  
4. Binding (“right” or “left”) defines how the left/right swipes for page turning are interpreted.