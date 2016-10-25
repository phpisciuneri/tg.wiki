### Strong Scaling Analysis

* Timing is for the first 200 iterations of the simulation
* No I/O other than simple logging
* Paragon simulations were for network contention set to 0 and prioritize balancing set to 1

|   | 1 | 20 | 40 | 60 | 80 | 100 | 120 | 140 | 160 |
|---|---|----|----|----|----|-----|-----|-----|-----|
| static | 44685.6712 | 3122.19662 | 1801.20164 | 1343.58246 | 1037.83235 | 916.29038 | 684.74769 | 722.979742 | 594.066927 |
| zoltan | | 2241.63151 | 1086.91349 |756.51555 |565.8172 |466.98668 |391.86092 |343.787502 |303.497113
| paragon8 | | 2037.37628 |1098.12973 |734.51761 |570.31471 |460.33318 |400.29528 |342.584999 |308.296655
| paragon16 | | 2020.91631 |1098.21275 |735.5713 |576.00353 |467.41019 |399.60207 |341.138864 |305.827432

[[https://github.com/phpisciuneri/tg/wiki/figs/ss.png]]