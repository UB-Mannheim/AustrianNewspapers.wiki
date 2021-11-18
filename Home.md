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
Building training set  [########################------------]  37135/53980  00:22:47 [3021.7851] Text line "" is empty after transformations 
Building training set  [##########################----------]  39063/53980  00:21:13 [3339.9409] Text line "" is empty after transformations 
Building training set  [##########################----------]  39075/53980  00:21:12 [3341.6370] Text line "" is empty after transformations 
Building training set  [##########################----------]  39105/53980  00:21:10 [3346.4863] Text line "" is empty after transformations 
Building training set  [##########################----------]  39109/53980  00:21:10 [3347.5681] Text line "" is empty after transformations 
Building training set  [##########################----------]  39196/53980  00:21:05 [3362.2098] Text line "" is empty after transformations 
Building training set  [##########################----------]  39435/53980  00:20:52 [3402.4703] Text line "" is empty after transformations 
Building training set  [#############################-------]  43515/53980  00:16:33 Traceback (most recent call last):
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/bin/ketos", line 10, in <module>
    sys.exit(cli())
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/core.py", line 1128, in __call__
    return self.main(*args, **kwargs)
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/core.py", line 1053, in main
    rv = self.invoke(ctx)
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/core.py", line 1659, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/core.py", line 1395, in invoke
    return ctx.invoke(self.callback, **ctx.params)
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/core.py", line 754, in invoke
    return __callback(*args, **kwargs)
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/click/decorators.py", line 26, in new_func
    return f(get_current_context(), *args, **kwargs)
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/kraken/ketos.py", line 569, in train
    trainer = KrakenTrainer.recognition_train_gen(hyper_params,
  File "/home/stweil/src/github/mittagessen/kraken/venv3.9/lib/python3.9/site-packages/kraken/lib/train.py", line 679, in recognition_train_gen
    for im in pool.imap_unordered(partial(_star_fun, gt_set.parse), training_data, 5):
  File "/usr/lib/python3.9/multiprocessing/pool.py", line 448, in <genexpr>
    return (item for chunk in result for item in chunk)
  File "/usr/lib/python3.9/multiprocessing/pool.py", line 870, in next
    raise value
multiprocessing.pool.MaybeEncodingError: Error sending result: '[{'text': 'Kornmehl fein Nr. 2 8 fl. 59 kr., „ „ 9 kr.', 'image': tensor([[[0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         ...,
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.]]]), 'baseline': [(194, 639), (342, 639), (420, 640), (497, 638), (541, 638), (808, 637), (859, 636), (924, 635), (975, 634), (1047, 639), (1157, 638), (1239, 633), (1310, 633)], 'boundary': [(194, 601), (1310, 601), (1310, 648), (194, 648)], 'im_mode': <built-in method mode of Tensor object at 0x7f350ccc1ef0>, 'preload': True, 'preparse': True}, {'text': 'Säcke werden ſeparat berechnet und im guten Zuſtande franco zum gleichen', 'image': tensor([[[0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         ...,
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.]]]), 'baseline': [(173, 689), (260, 688), (391, 687), (523, 686), (685, 686), (776, 685), (834, 684), (940, 684), (1101, 682), (1217, 682), (1300, 680), (1436, 678)], 'boundary': [(173, 648), (1436, 648), (1436, 697), (173, 697)], 'im_mode': <built-in method mode of Tensor object at 0x7f346c369770>, 'preload': True, 'preparse': True}, {'text': 'Preiſe zurückgenommen. 23', 'image': tensor([[[0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         ...,
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.]]]), 'baseline': [(92, 730), (471, 725), (1413, 720), (1419, 725), (1434, 727)], 'boundary': [(93, 688), (1434, 688), (1434, 747), (93, 747)], 'im_mode': <built-in method mode of Tensor object at 0x7f346c369e50>, 'preload': True, 'preparse': True}, {'text': 'Verſteigerungs⸗Kundmachung.', 'image': tensor([[[0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         ...,
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.]]]), 'baseline': [(349, 816), (1176, 808)], 'boundary': [(349, 751), (1178, 751), (1178, 829), (349, 829)], 'im_mode': <built-in method mode of Tensor object at 0x7f346c3697c0>, 'preload': True, 'preparse': True}, {'text': 'Am 4. Juli d. Js. um 9 Uhr früh angefangen, werden im Hauſe Nr. 57', 'image': tensor([[[0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         ...,
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.],
         [0., 0., 0.,  ..., 0., 0., 0.]]]), 'baseline': [(172, 868), (231, 869), (282, 868), (372, 868), (418, 867), (497, 864), (568, 865), (610, 865), (692, 863), (804, 862), (973, 861), (1122, 861), (1180, 861), (1297, 859), (1373, 859), (1436, 858)], 'boundary': [(174, 826), (1436, 826), (1436, 878), (174, 878)], 'im_mode': <built-in method mode of Tensor object at 0x7f346c3692c0>, 'preload': True, 'preparse': True}]'. Reason: 'RuntimeError('falseINTERNAL ASSERT FAILED at "../aten/src/ATen/MapAllocator.cpp":300, please report a bug to PyTorch. unable to write to file </torch_3110641_1359>')'

real    69m3,582s
user    628m1,017s
sys     224m17,866s
```
