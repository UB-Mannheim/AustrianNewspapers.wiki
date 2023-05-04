## Training with AustrianNewspaper 1.x

See https://github.com/tesseract-ocr/tesstrain/wiki/AustrianNewspapers.

## Training with AustrianNewspaper 2.0

Create GT line pairs from images and PAGE XML files with [PAGETools](https://github.com/uniwue-zpd/PAGETools) or
`page2img.py` from [format-converters](https://github.com/OCR-D/format-converters).
Then use tesstrain.

```
# Prepare GT lines.
cd data
for set in TrainingSet_ONB_Newseye_GT_M1+ ValidationSet_ONB_Newseye_GT_M1+; do
(
  cd $set
  mkdir -p gt
  cd GT-PAGE
  page2img.py -p 2013-07-15 -o ../gt -t -v *xml
  # Optionally decompose the line texts.
  cd ../gt
  find -name "*.txt"|xargs decompose.py
)
done
```

```
cd $HOME/src/github/tesseract-ocr/tesstrain
mkdir data/ONB
mkdir -p data/ONB-ground-truth
cd data/ONB-ground-truth
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/data/TrainingSet_ONB_Newseye_GT_M1+/gt t-gt
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/data/ValidationSet_ONB_Newseye_GT_M1+/gt v-gt
for txt in $(find */ -name "*.txt"); do mv -v $txt ${txt/.txt/.gt.txt}; done
make MODEL_NAME=ONB unicharset
make MODEL_NAME=ONB lists
```