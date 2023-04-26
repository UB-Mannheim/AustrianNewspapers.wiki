# Fixing confusions, typos and undo normalization
This site contains information of the revaluating process and the gained insights.

The process is supported by an semi-automatic workflow:
* Revaluating the dataset with trained models, e.g. GT4HistOCR
* Manually checking the results with [GTCheck](https://github.com/JKamlah/GTCheck)

## Revaluated confusions
- ¬ --> = || ¬ || ₌ || — || — || - || ⸗ || DOUBLE HYPHEN ||EQUAL TO
- s --> ſ 
- s --> f <-- ſ

### To-Do

### Symbolics
a --> b   
If a from the dataset is replaced with b in the ocr result, replace a with b  
a --> b || c  
If a from the dataset is replaced with b or c in the ocr result, replace it with the pendant  
a <--> b  is the same as a --> b, b --> a  
If a or b from the dataset is replaced with b or a in the ocr result, replace it with the pendant  
a --> b <-- c  
If a from the dataset is replaced with b in the ocr result, replace it with c  
(highly risky step, and needs to be checked carefully!!)

## Insights
* Artefacts of (possible) preocr process, e.g. ii instead of n, should be cleaned

