## 2.0.0 

### What's new?
Release 2.0.0 is a revised version according to the OCR-D-GT-Guidelines Level 2. 
Changes were made to the textual content, baselines, polygonal features, region tags and IDs of the PAGE-XML files as well as to the README and the repo folder structure.

### Changes to the project structure
*  Change folder structure and README according to [OCRD-GT-Repo-Template](https://github.com/tboenig/gt-repo-template)
   * Keep Validation and Trainingsset
*  Delete gt linepairs

### Enhancements PAGE-XML
* Standardisation of glyphs
  * Double oblique hyphen (⸗)
  * Em dash (—) instead of En dash (–)
  * Different variations of asterisks uniformed to asterisk (*)
* Enhancements and standardisation according to [OCR-D Ground Truth Guidelines Level 2](https://tboenig.github.io/gt-guidelines/html/trans/level_2_2.html)
  * Long s (ſ)
  * R rotunda (ꝛ)
  * Fractions (¼ ½ ¾ ⅐ ⅑ ⅒ ⅓ ⅔ ⅕ ⅖ ⅗ ⅘ ⅙ ⅚ ⅛ ⅜ ⅝ ⅞)
  * Fraction slash (⁄) (U+2044), if
    * can't be transcribed by a unicode fraction representation
    * numerator and denominator are not on the same baseline height
* Labeling of text regions
  * header 
  * headings 
  * paragraphs 
  * footer
  * reference
* Correcting reading order
* Unique IDs based on the new reading order

### Changes compared to release 1.0.0