Welcome to the AustrianNewspapers wiki!

## Training Kraken with AustrianNewspapers

It was tested on 2021-11-18 with latest AustrianNewspapers and Kraken from GitHub.

```
ls TrainingSet_ONB_Newseye_GT_M1+/*xml >list.train
ls ValidationSet_ONB_Newseye_GT_M1+/*xml >list.eval
time nice ketos train -f page -t list.train -e list.eval -o austriannewspapers -d cuda:0 --preload --threads 32 --lag 20 -r 0.0001 -B 1 -w 0 -s '[1,120,0,1 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 S1(1x0)1,3 Lbx200 Do0.1,2 Lbx200 Do.1,2 Lbx200 Do]'
Building training set  [#-----------------------------------]  2110/53980  00:13:09  [36.8371] Text line "" is empty after transformations 
Building training set  [#-----------------------------------]  2847/53980  00:14:16  [52.2694] No boundary given for line 
Building training set  [##----------------------------------]  3929/53980  00:14:37  [73.5322] No boundary given for line 
Building training set  [##----------------------------------]  3977/53980  00:14:39  [74.6955] No boundary given for line 
Building training set  [###---------------------------------]  5600/53980  00:15:40  [114.1772] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6695/53980  00:16:42  [147.5183] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6784/53980  00:16:44  [149.6519] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6785/53980  00:16:44  [149.7190] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6791/53980  00:16:47  [150.0795] Text line "" is empty after transformations 
[150.1191] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6797/53980  00:16:47  [150.3513] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6798/53980  00:16:46  [150.4424] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6804/53980  00:16:46  [150.8330] Text line "" is empty after transformations 
[150.8335] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6807/53980  00:16:49  [150.9921] Text line "" is empty after transformations 
[151.0413] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6815/53980  00:16:49  [151.5072] Text line "" is empty after transformations 
[151.5077] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6820/53980  00:16:49  [151.8785] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6836/53980  00:16:52  [152.1064] Text line "" is empty after transformations 
[152.1065] Text line "" is empty after transformations 
[152.2932] Text line "" is empty after transformations 
[152.2971] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6844/53980  00:16:51  [152.6193] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6847/53980  00:16:51  [152.7810] Text line "" is empty after transformations 
[152.8248] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6851/53980  00:16:51  [153.0566] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  6854/53980  00:16:55  [153.1822] Text line "" is empty after transformations 
Building training set  [####--------------------------------]  7300/53980  00:17:45  [172.5671] Text line "" is empty after transformations 
Building training set  [#####-------------------------------]  7863/53980  00:18:31  [195.3467] Text line "" is empty after transformations 
Building training set  [#####-------------------------------]  8603/53980  00:19:06  [220.7014] Text line "" is empty after transformations 
Building training set  [######------------------------------]  10314/53980  00:19:35 [283.3722] Text line "" is empty after transformations 
Building training set  [#######-----------------------------]  11875/53980  00:20:54 [359.6720] Text line "" is empty after transformations 
[359.7049] Text line "" is empty after transformations 
Building training set  [########----------------------------]  12191/53980  00:21:13 [377.1624] Text line "" is empty after transformations 
[377.1626] Text line "" is empty after transformations 
Building training set  [########----------------------------]  12194/53980  00:21:13 [377.3784] Text line "" is empty after transformations 
Building training set  [#########---------------------------]  13573/53980  00:22:10 [452.6622] Text line "" is empty after transformations 
Building training set  [##########--------------------------]  15360/53980  00:23:31 [566.7300] Text line "" is empty after transformations 
Building training set  [##########--------------------------]  15382/53980  00:23:32 [568.2695] Text line "" is empty after transformations 
[568.2697] Text line "" is empty after transformations 
Building training set  [##########--------------------------]  15395/53980  00:23:31 [568.9404] Text line "" is empty after transformations 
[...]
```
