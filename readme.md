# Energy Use Per Capita
Ryan Doyle

## Importing the Data

``` python
import pandas as pd
import datetime as dt
import seaborn as sns
import matplotlib.pyplot as plt
import statsmodels.api as sm
import sklearn as sk
from plotnine import *

###pd.set_option('display.max_rows', None)
pd.set_option('display.max_columns', None)

owid_data = pd.read_csv('/Users/ryandoyle/Desktop/DataWrangling/owid-energy-data.csv')

print(owid_data.head(50))

print(owid_data.shape)

owid_data.describe()
```

              country  year iso_code  population  gdp  biofuel_cons_change_pct  \
    0   ASEAN (Ember)  2000      NaN         NaN  NaN                      NaN   
    1   ASEAN (Ember)  2001      NaN         NaN  NaN                      NaN   
    2   ASEAN (Ember)  2002      NaN         NaN  NaN                      NaN   
    3   ASEAN (Ember)  2003      NaN         NaN  NaN                      NaN   
    4   ASEAN (Ember)  2004      NaN         NaN  NaN                      NaN   
    5   ASEAN (Ember)  2005      NaN         NaN  NaN                      NaN   
    6   ASEAN (Ember)  2006      NaN         NaN  NaN                      NaN   
    7   ASEAN (Ember)  2007      NaN         NaN  NaN                      NaN   
    8   ASEAN (Ember)  2008      NaN         NaN  NaN                      NaN   
    9   ASEAN (Ember)  2009      NaN         NaN  NaN                      NaN   
    10  ASEAN (Ember)  2010      NaN         NaN  NaN                      NaN   
    11  ASEAN (Ember)  2011      NaN         NaN  NaN                      NaN   
    12  ASEAN (Ember)  2012      NaN         NaN  NaN                      NaN   
    13  ASEAN (Ember)  2013      NaN         NaN  NaN                      NaN   
    14  ASEAN (Ember)  2014      NaN         NaN  NaN                      NaN   
    15  ASEAN (Ember)  2015      NaN         NaN  NaN                      NaN   
    16  ASEAN (Ember)  2016      NaN         NaN  NaN                      NaN   
    17  ASEAN (Ember)  2017      NaN         NaN  NaN                      NaN   
    18  ASEAN (Ember)  2018      NaN         NaN  NaN                      NaN   
    19  ASEAN (Ember)  2019      NaN         NaN  NaN                      NaN   
    20  ASEAN (Ember)  2020      NaN         NaN  NaN                      NaN   
    21  ASEAN (Ember)  2021      NaN         NaN  NaN                      NaN   
    22  ASEAN (Ember)  2022      NaN         NaN  NaN                      NaN   
    23  ASEAN (Ember)  2023      NaN         NaN  NaN                      NaN   
    24  ASEAN (Ember)  2024      NaN         NaN  NaN                      NaN   
    25  ASEAN (Ember)  2025      NaN         NaN  NaN                      NaN   
    26    Afghanistan  1900      AFG   4707744.0  NaN                      NaN   
    27    Afghanistan  1901      AFG   4751177.0  NaN                      NaN   
    28    Afghanistan  1902      AFG   4802500.0  NaN                      NaN   
    29    Afghanistan  1903      AFG   4861833.0  NaN                      NaN   
    30    Afghanistan  1904      AFG   4921891.0  NaN                      NaN   
    31    Afghanistan  1905      AFG   4982681.0  NaN                      NaN   
    32    Afghanistan  1906      AFG   5044212.0  NaN                      NaN   
    33    Afghanistan  1907      AFG   5106495.0  NaN                      NaN   
    34    Afghanistan  1908      AFG   5169536.0  NaN                      NaN   
    35    Afghanistan  1909      AFG   5300178.0  NaN                      NaN   
    36    Afghanistan  1910      AFG   5504191.0  NaN                      NaN   
    37    Afghanistan  1911      AFG   5787792.0  NaN                      NaN   
    38    Afghanistan  1912      AFG   6157669.0  NaN                      NaN   
    39    Afghanistan  1913      AFG   6621025.0  NaN                      NaN   
    40    Afghanistan  1914      AFG   7119235.0  NaN                      NaN   
    41    Afghanistan  1915      AFG   7654918.0  NaN                      NaN   
    42    Afghanistan  1916      AFG   8230894.0  NaN                      NaN   
    43    Afghanistan  1917      AFG   8850190.0  NaN                      NaN   
    44    Afghanistan  1918      AFG   9529174.0  NaN                      NaN   
    45    Afghanistan  1919      AFG   9976355.0  NaN                      NaN   
    46    Afghanistan  1920      AFG  10188845.0  NaN                      NaN   
    47    Afghanistan  1921      AFG  10162753.0  NaN                      NaN   
    48    Afghanistan  1922      AFG   9893152.0  NaN                      NaN   
    49    Afghanistan  1923      AFG   9374030.0  NaN                      NaN   

        biofuel_cons_change_twh  biofuel_cons_per_capita  biofuel_consumption  \
    0                       NaN                      NaN                  NaN   
    1                       NaN                      NaN                  NaN   
    2                       NaN                      NaN                  NaN   
    3                       NaN                      NaN                  NaN   
    4                       NaN                      NaN                  NaN   
    5                       NaN                      NaN                  NaN   
    6                       NaN                      NaN                  NaN   
    7                       NaN                      NaN                  NaN   
    8                       NaN                      NaN                  NaN   
    9                       NaN                      NaN                  NaN   
    10                      NaN                      NaN                  NaN   
    11                      NaN                      NaN                  NaN   
    12                      NaN                      NaN                  NaN   
    13                      NaN                      NaN                  NaN   
    14                      NaN                      NaN                  NaN   
    15                      NaN                      NaN                  NaN   
    16                      NaN                      NaN                  NaN   
    17                      NaN                      NaN                  NaN   
    18                      NaN                      NaN                  NaN   
    19                      NaN                      NaN                  NaN   
    20                      NaN                      NaN                  NaN   
    21                      NaN                      NaN                  NaN   
    22                      NaN                      NaN                  NaN   
    23                      NaN                      NaN                  NaN   
    24                      NaN                      NaN                  NaN   
    25                      NaN                      NaN                  NaN   
    26                      NaN                      NaN                  NaN   
    27                      NaN                      NaN                  NaN   
    28                      NaN                      NaN                  NaN   
    29                      NaN                      NaN                  NaN   
    30                      NaN                      NaN                  NaN   
    31                      NaN                      NaN                  NaN   
    32                      NaN                      NaN                  NaN   
    33                      NaN                      NaN                  NaN   
    34                      NaN                      NaN                  NaN   
    35                      NaN                      NaN                  NaN   
    36                      NaN                      NaN                  NaN   
    37                      NaN                      NaN                  NaN   
    38                      NaN                      NaN                  NaN   
    39                      NaN                      NaN                  NaN   
    40                      NaN                      NaN                  NaN   
    41                      NaN                      NaN                  NaN   
    42                      NaN                      NaN                  NaN   
    43                      NaN                      NaN                  NaN   
    44                      NaN                      NaN                  NaN   
    45                      NaN                      NaN                  NaN   
    46                      NaN                      NaN                  NaN   
    47                      NaN                      NaN                  NaN   
    48                      NaN                      NaN                  NaN   
    49                      NaN                      NaN                  NaN   

        biofuel_elec_per_capita  biofuel_electricity  biofuel_share_elec  \
    0                       NaN                 5.87               1.550   
    1                       NaN                 6.46               1.595   
    2                       NaN                 6.62               1.528   
    3                       NaN                 7.44               1.623   
    4                       NaN                 8.39               1.689   
    5                       NaN                 8.79               1.682   
    6                       NaN                 8.52               1.557   
    7                       NaN                10.23               1.767   
    8                       NaN                10.53               1.743   
    9                       NaN                10.87               1.740   
    10                      NaN                13.69               1.993   
    11                      NaN                15.53               2.166   
    12                      NaN                16.76               2.158   
    13                      NaN                18.03               2.208   
    14                      NaN                18.43               2.133   
    15                      NaN                19.97               2.201   
    16                      NaN                22.07               2.277   
    17                      NaN                24.44               2.425   
    18                      NaN                28.51               2.662   
    19                      NaN                29.00               2.584   
    20                      NaN                28.97               2.601   
    21                      NaN                32.95               2.848   
    22                      NaN                39.39               3.224   
    23                      NaN                42.23               3.318   
    24                      NaN                41.83               3.094   
    25                      NaN                37.39               2.729   
    26                      NaN                  NaN                 NaN   
    27                      NaN                  NaN                 NaN   
    28                      NaN                  NaN                 NaN   
    29                      NaN                  NaN                 NaN   
    30                      NaN                  NaN                 NaN   
    31                      NaN                  NaN                 NaN   
    32                      NaN                  NaN                 NaN   
    33                      NaN                  NaN                 NaN   
    34                      NaN                  NaN                 NaN   
    35                      NaN                  NaN                 NaN   
    36                      NaN                  NaN                 NaN   
    37                      NaN                  NaN                 NaN   
    38                      NaN                  NaN                 NaN   
    39                      NaN                  NaN                 NaN   
    40                      NaN                  NaN                 NaN   
    41                      NaN                  NaN                 NaN   
    42                      NaN                  NaN                 NaN   
    43                      NaN                  NaN                 NaN   
    44                      NaN                  NaN                 NaN   
    45                      NaN                  NaN                 NaN   
    46                      NaN                  NaN                 NaN   
    47                      NaN                  NaN                 NaN   
    48                      NaN                  NaN                 NaN   
    49                      NaN                  NaN                 NaN   

        biofuel_share_energy  carbon_intensity_elec  coal_cons_change_pct  \
    0                    NaN                 572.58                   NaN   
    1                    NaN                 570.27                   NaN   
    2                    NaN                 572.68                   NaN   
    3                    NaN                 577.02                   NaN   
    4                    NaN                 583.64                   NaN   
    5                    NaN                 585.25                   NaN   
    6                    NaN                 584.48                   NaN   
    7                    NaN                 588.21                   NaN   
    8                    NaN                 578.48                   NaN   
    9                    NaN                 579.58                   NaN   
    10                   NaN                 584.33                   NaN   
    11                   NaN                 577.88                   NaN   
    12                   NaN                 576.57                   NaN   
    13                   NaN                 572.96                   NaN   
    14                   NaN                 579.28                   NaN   
    15                   NaN                 594.80                   NaN   
    16                   NaN                 591.28                   NaN   
    17                   NaN                 571.90                   NaN   
    18                   NaN                 577.85                   NaN   
    19                   NaN                 597.66                   NaN   
    20                   NaN                 589.23                   NaN   
    21                   NaN                 571.41                   NaN   
    22                   NaN                 554.19                   NaN   
    23                   NaN                 568.73                   NaN   
    24                   NaN                 571.72                   NaN   
    25                   NaN                 565.01                   NaN   
    26                   NaN                    NaN                   NaN   
    27                   NaN                    NaN                   NaN   
    28                   NaN                    NaN                   NaN   
    29                   NaN                    NaN                   NaN   
    30                   NaN                    NaN                   NaN   
    31                   NaN                    NaN                   NaN   
    32                   NaN                    NaN                   NaN   
    33                   NaN                    NaN                   NaN   
    34                   NaN                    NaN                   NaN   
    35                   NaN                    NaN                   NaN   
    36                   NaN                    NaN                   NaN   
    37                   NaN                    NaN                   NaN   
    38                   NaN                    NaN                   NaN   
    39                   NaN                    NaN                   NaN   
    40                   NaN                    NaN                   NaN   
    41                   NaN                    NaN                   NaN   
    42                   NaN                    NaN                   NaN   
    43                   NaN                    NaN                   NaN   
    44                   NaN                    NaN                   NaN   
    45                   NaN                    NaN                   NaN   
    46                   NaN                    NaN                   NaN   
    47                   NaN                    NaN                   NaN   
    48                   NaN                    NaN                   NaN   
    49                   NaN                    NaN                   NaN   

        coal_cons_change_twh  coal_cons_per_capita  coal_consumption  \
    0                    NaN                   NaN               NaN   
    1                    NaN                   NaN               NaN   
    2                    NaN                   NaN               NaN   
    3                    NaN                   NaN               NaN   
    4                    NaN                   NaN               NaN   
    5                    NaN                   NaN               NaN   
    6                    NaN                   NaN               NaN   
    7                    NaN                   NaN               NaN   
    8                    NaN                   NaN               NaN   
    9                    NaN                   NaN               NaN   
    10                   NaN                   NaN               NaN   
    11                   NaN                   NaN               NaN   
    12                   NaN                   NaN               NaN   
    13                   NaN                   NaN               NaN   
    14                   NaN                   NaN               NaN   
    15                   NaN                   NaN               NaN   
    16                   NaN                   NaN               NaN   
    17                   NaN                   NaN               NaN   
    18                   NaN                   NaN               NaN   
    19                   NaN                   NaN               NaN   
    20                   NaN                   NaN               NaN   
    21                   NaN                   NaN               NaN   
    22                   NaN                   NaN               NaN   
    23                   NaN                   NaN               NaN   
    24                   NaN                   NaN               NaN   
    25                   NaN                   NaN               NaN   
    26                   NaN                   NaN               NaN   
    27                   NaN                   NaN               NaN   
    28                   NaN                   NaN               NaN   
    29                   NaN                   NaN               NaN   
    30                   NaN                   NaN               NaN   
    31                   NaN                   NaN               NaN   
    32                   NaN                   NaN               NaN   
    33                   NaN                   NaN               NaN   
    34                   NaN                   NaN               NaN   
    35                   NaN                   NaN               NaN   
    36                   NaN                   NaN               NaN   
    37                   NaN                   NaN               NaN   
    38                   NaN                   NaN               NaN   
    39                   NaN                   NaN               NaN   
    40                   NaN                   NaN               NaN   
    41                   NaN                   NaN               NaN   
    42                   NaN                   NaN               NaN   
    43                   NaN                   NaN               NaN   
    44                   NaN                   NaN               NaN   
    45                   NaN                   NaN               NaN   
    46                   NaN                   NaN               NaN   
    47                   NaN                   NaN               NaN   
    48                   NaN                   NaN               NaN   
    49                   NaN                   NaN               NaN   

        coal_elec_per_capita  coal_electricity  coal_prod_change_pct  \
    0                    NaN             76.03                   NaN   
    1                    NaN             86.26                   NaN   
    2                    NaN             93.43                   NaN   
    3                    NaN            102.01                   NaN   
    4                    NaN            115.01                   NaN   
    5                    NaN            124.53                   NaN   
    6                    NaN            138.08                   NaN   
    7                    NaN            155.70                   NaN   
    8                    NaN            152.03                   NaN   
    9                    NaN            162.79                   NaN   
    10                   NaN            187.49                   NaN   
    11                   NaN            211.18                   NaN   
    12                   NaN            242.69                   NaN   
    13                   NaN            257.10                   NaN   
    14                   NaN            282.54                   NaN   
    15                   NaN            321.14                   NaN   
    16                   NaN            364.27                   NaN   
    17                   NaN            383.71                   NaN   
    18                   NaN            433.99                   NaN   
    19                   NaN            483.31                   NaN   
    20                   NaN            505.77                   NaN   
    21                   NaN            504.85                   NaN   
    22                   NaN            508.35                   NaN   
    23                   NaN            554.95                   NaN   
    24                   NaN            603.60                   NaN   
    25                   NaN            610.43                   NaN   
    26                   NaN               NaN                   NaN   
    27                   NaN               NaN                   NaN   
    28                   NaN               NaN                   NaN   
    29                   NaN               NaN                   NaN   
    30                   NaN               NaN                   NaN   
    31                   NaN               NaN                   NaN   
    32                   NaN               NaN                   NaN   
    33                   NaN               NaN                   NaN   
    34                   NaN               NaN                   NaN   
    35                   NaN               NaN                   NaN   
    36                   NaN               NaN                   NaN   
    37                   NaN               NaN                   NaN   
    38                   NaN               NaN                   NaN   
    39                   NaN               NaN                   NaN   
    40                   NaN               NaN                   NaN   
    41                   NaN               NaN                   NaN   
    42                   NaN               NaN                   NaN   
    43                   NaN               NaN                   NaN   
    44                   NaN               NaN                   NaN   
    45                   NaN               NaN                   NaN   
    46                   NaN               NaN                   NaN   
    47                   NaN               NaN                   NaN   
    48                   NaN               NaN                   NaN   
    49                   NaN               NaN                   NaN   

        coal_prod_change_twh  coal_prod_per_capita  coal_production  \
    0                    NaN                   NaN              NaN   
    1                    NaN                   NaN              NaN   
    2                    NaN                   NaN              NaN   
    3                    NaN                   NaN              NaN   
    4                    NaN                   NaN              NaN   
    5                    NaN                   NaN              NaN   
    6                    NaN                   NaN              NaN   
    7                    NaN                   NaN              NaN   
    8                    NaN                   NaN              NaN   
    9                    NaN                   NaN              NaN   
    10                   NaN                   NaN              NaN   
    11                   NaN                   NaN              NaN   
    12                   NaN                   NaN              NaN   
    13                   NaN                   NaN              NaN   
    14                   NaN                   NaN              NaN   
    15                   NaN                   NaN              NaN   
    16                   NaN                   NaN              NaN   
    17                   NaN                   NaN              NaN   
    18                   NaN                   NaN              NaN   
    19                   NaN                   NaN              NaN   
    20                   NaN                   NaN              NaN   
    21                   NaN                   NaN              NaN   
    22                   NaN                   NaN              NaN   
    23                   NaN                   NaN              NaN   
    24                   NaN                   NaN              NaN   
    25                   NaN                   NaN              NaN   
    26                   NaN                   0.0              0.0   
    27                   0.0                   0.0              0.0   
    28                   0.0                   0.0              0.0   
    29                   0.0                   0.0              0.0   
    30                   0.0                   0.0              0.0   
    31                   0.0                   0.0              0.0   
    32                   0.0                   0.0              0.0   
    33                   0.0                   0.0              0.0   
    34                   0.0                   0.0              0.0   
    35                   0.0                   0.0              0.0   
    36                   0.0                   0.0              0.0   
    37                   0.0                   0.0              0.0   
    38                   0.0                   0.0              0.0   
    39                   0.0                   0.0              0.0   
    40                   0.0                   0.0              0.0   
    41                   0.0                   0.0              0.0   
    42                   0.0                   0.0              0.0   
    43                   0.0                   0.0              0.0   
    44                   0.0                   0.0              0.0   
    45                   0.0                   0.0              0.0   
    46                   0.0                   0.0              0.0   
    47                   0.0                   0.0              0.0   
    48                   0.0                   0.0              0.0   
    49                   0.0                   0.0              0.0   

        coal_share_elec  coal_share_energy  electricity_demand  \
    0            20.073                NaN              378.76   
    1            21.294                NaN              405.09   
    2            21.568                NaN              433.19   
    3            22.258                NaN              458.30   
    4            23.159                NaN              496.61   
    5            23.825                NaN              522.68   
    6            25.235                NaN              547.17   
    7            26.892                NaN              578.98   
    8            25.172                NaN              603.96   
    9            26.064                NaN              624.57   
    10           27.297                NaN              686.86   
    11           29.450                NaN              717.07   
    12           31.252                NaN              776.57   
    13           31.479                NaN              816.74   
    14           32.703                NaN              863.97   
    15           35.398                NaN              907.23   
    16           37.579                NaN              969.34   
    17           38.071                NaN             1007.89   
    18           40.522                NaN             1071.01   
    19           43.068                NaN             1122.19   
    20           45.416                NaN             1113.63   
    21           43.639                NaN             1156.89   
    22           41.613                NaN             1221.62   
    23           43.607                NaN             1272.63   
    24           44.641                NaN             1352.11   
    25           44.562                NaN             1369.85   
    26              NaN                NaN                 NaN   
    27              NaN                NaN                 NaN   
    28              NaN                NaN                 NaN   
    29              NaN                NaN                 NaN   
    30              NaN                NaN                 NaN   
    31              NaN                NaN                 NaN   
    32              NaN                NaN                 NaN   
    33              NaN                NaN                 NaN   
    34              NaN                NaN                 NaN   
    35              NaN                NaN                 NaN   
    36              NaN                NaN                 NaN   
    37              NaN                NaN                 NaN   
    38              NaN                NaN                 NaN   
    39              NaN                NaN                 NaN   
    40              NaN                NaN                 NaN   
    41              NaN                NaN                 NaN   
    42              NaN                NaN                 NaN   
    43              NaN                NaN                 NaN   
    44              NaN                NaN                 NaN   
    45              NaN                NaN                 NaN   
    46              NaN                NaN                 NaN   
    47              NaN                NaN                 NaN   
    48              NaN                NaN                 NaN   
    49              NaN                NaN                 NaN   

        electricity_demand_per_capita  electricity_generation  \
    0                             NaN                  378.76   
    1                             NaN                  405.09   
    2                             NaN                  433.19   
    3                             NaN                  458.30   
    4                             NaN                  496.61   
    5                             NaN                  522.68   
    6                             NaN                  547.17   
    7                             NaN                  578.98   
    8                             NaN                  603.96   
    9                             NaN                  624.57   
    10                            NaN                  686.86   
    11                            NaN                  717.07   
    12                            NaN                  776.57   
    13                            NaN                  816.74   
    14                            NaN                  863.97   
    15                            NaN                  907.23   
    16                            NaN                  969.34   
    17                            NaN                 1007.89   
    18                            NaN                 1071.01   
    19                            NaN                 1122.19   
    20                            NaN                 1113.63   
    21                            NaN                 1156.89   
    22                            NaN                 1221.62   
    23                            NaN                 1272.63   
    24                            NaN                 1352.11   
    25                            NaN                 1369.85   
    26                            NaN                     NaN   
    27                            NaN                     NaN   
    28                            NaN                     NaN   
    29                            NaN                     NaN   
    30                            NaN                     NaN   
    31                            NaN                     NaN   
    32                            NaN                     NaN   
    33                            NaN                     NaN   
    34                            NaN                     NaN   
    35                            NaN                     NaN   
    36                            NaN                     NaN   
    37                            NaN                     NaN   
    38                            NaN                     NaN   
    39                            NaN                     NaN   
    40                            NaN                     NaN   
    41                            NaN                     NaN   
    42                            NaN                     NaN   
    43                            NaN                     NaN   
    44                            NaN                     NaN   
    45                            NaN                     NaN   
    46                            NaN                     NaN   
    47                            NaN                     NaN   
    48                            NaN                     NaN   
    49                            NaN                     NaN   

        electricity_share_energy  energy_cons_change_pct  energy_cons_change_twh  \
    0                        NaN                     NaN                     NaN   
    1                        NaN                     NaN                     NaN   
    2                        NaN                     NaN                     NaN   
    3                        NaN                     NaN                     NaN   
    4                        NaN                     NaN                     NaN   
    5                        NaN                     NaN                     NaN   
    6                        NaN                     NaN                     NaN   
    7                        NaN                     NaN                     NaN   
    8                        NaN                     NaN                     NaN   
    9                        NaN                     NaN                     NaN   
    10                       NaN                     NaN                     NaN   
    11                       NaN                     NaN                     NaN   
    12                       NaN                     NaN                     NaN   
    13                       NaN                     NaN                     NaN   
    14                       NaN                     NaN                     NaN   
    15                       NaN                     NaN                     NaN   
    16                       NaN                     NaN                     NaN   
    17                       NaN                     NaN                     NaN   
    18                       NaN                     NaN                     NaN   
    19                       NaN                     NaN                     NaN   
    20                       NaN                     NaN                     NaN   
    21                       NaN                     NaN                     NaN   
    22                       NaN                     NaN                     NaN   
    23                       NaN                     NaN                     NaN   
    24                       NaN                     NaN                     NaN   
    25                       NaN                     NaN                     NaN   
    26                       NaN                     NaN                     NaN   
    27                       NaN                     NaN                     NaN   
    28                       NaN                     NaN                     NaN   
    29                       NaN                     NaN                     NaN   
    30                       NaN                     NaN                     NaN   
    31                       NaN                     NaN                     NaN   
    32                       NaN                     NaN                     NaN   
    33                       NaN                     NaN                     NaN   
    34                       NaN                     NaN                     NaN   
    35                       NaN                     NaN                     NaN   
    36                       NaN                     NaN                     NaN   
    37                       NaN                     NaN                     NaN   
    38                       NaN                     NaN                     NaN   
    39                       NaN                     NaN                     NaN   
    40                       NaN                     NaN                     NaN   
    41                       NaN                     NaN                     NaN   
    42                       NaN                     NaN                     NaN   
    43                       NaN                     NaN                     NaN   
    44                       NaN                     NaN                     NaN   
    45                       NaN                     NaN                     NaN   
    46                       NaN                     NaN                     NaN   
    47                       NaN                     NaN                     NaN   
    48                       NaN                     NaN                     NaN   
    49                       NaN                     NaN                     NaN   

        energy_per_capita  energy_per_gdp  fossil_cons_change_pct  \
    0                 NaN             NaN                     NaN   
    1                 NaN             NaN                     NaN   
    2                 NaN             NaN                     NaN   
    3                 NaN             NaN                     NaN   
    4                 NaN             NaN                     NaN   
    5                 NaN             NaN                     NaN   
    6                 NaN             NaN                     NaN   
    7                 NaN             NaN                     NaN   
    8                 NaN             NaN                     NaN   
    9                 NaN             NaN                     NaN   
    10                NaN             NaN                     NaN   
    11                NaN             NaN                     NaN   
    12                NaN             NaN                     NaN   
    13                NaN             NaN                     NaN   
    14                NaN             NaN                     NaN   
    15                NaN             NaN                     NaN   
    16                NaN             NaN                     NaN   
    17                NaN             NaN                     NaN   
    18                NaN             NaN                     NaN   
    19                NaN             NaN                     NaN   
    20                NaN             NaN                     NaN   
    21                NaN             NaN                     NaN   
    22                NaN             NaN                     NaN   
    23                NaN             NaN                     NaN   
    24                NaN             NaN                     NaN   
    25                NaN             NaN                     NaN   
    26                NaN             NaN                     NaN   
    27                NaN             NaN                     NaN   
    28                NaN             NaN                     NaN   
    29                NaN             NaN                     NaN   
    30                NaN             NaN                     NaN   
    31                NaN             NaN                     NaN   
    32                NaN             NaN                     NaN   
    33                NaN             NaN                     NaN   
    34                NaN             NaN                     NaN   
    35                NaN             NaN                     NaN   
    36                NaN             NaN                     NaN   
    37                NaN             NaN                     NaN   
    38                NaN             NaN                     NaN   
    39                NaN             NaN                     NaN   
    40                NaN             NaN                     NaN   
    41                NaN             NaN                     NaN   
    42                NaN             NaN                     NaN   
    43                NaN             NaN                     NaN   
    44                NaN             NaN                     NaN   
    45                NaN             NaN                     NaN   
    46                NaN             NaN                     NaN   
    47                NaN             NaN                     NaN   
    48                NaN             NaN                     NaN   
    49                NaN             NaN                     NaN   

        fossil_cons_change_twh  fossil_elec_per_capita  fossil_electricity  \
    0                      NaN                     NaN              305.53   
    1                      NaN                     NaN              327.90   
    2                      NaN                     NaN              356.66   
    3                      NaN                     NaN              381.91   
    4                      NaN                     NaN              418.66   
    5                      NaN                     NaN              443.49   
    6                      NaN                     NaN              460.91   
    7                      NaN                     NaN              488.16   
    8                      NaN                     NaN              504.35   
    9                      NaN                     NaN              520.28   
    10                     NaN                     NaN              573.64   
    11                     NaN                     NaN              582.38   
    12                     NaN                     NaN              624.20   
    13                     NaN                     NaN              650.60   
    14                     NaN                     NaN              691.53   
    15                     NaN                     NaN              740.46   
    16                     NaN                     NaN              774.71   
    17                     NaN                     NaN              771.81   
    18                     NaN                     NaN              820.11   
    19                     NaN                     NaN              887.16   
    20                     NaN                     NaN              855.13   
    21                     NaN                     NaN              858.40   
    22                     NaN                     NaN              878.82   
    23                     NaN                     NaN              939.65   
    24                     NaN                     NaN             1002.17   
    25                     NaN                     NaN             1000.73   
    26                     NaN                     NaN                 NaN   
    27                     NaN                     NaN                 NaN   
    28                     NaN                     NaN                 NaN   
    29                     NaN                     NaN                 NaN   
    30                     NaN                     NaN                 NaN   
    31                     NaN                     NaN                 NaN   
    32                     NaN                     NaN                 NaN   
    33                     NaN                     NaN                 NaN   
    34                     NaN                     NaN                 NaN   
    35                     NaN                     NaN                 NaN   
    36                     NaN                     NaN                 NaN   
    37                     NaN                     NaN                 NaN   
    38                     NaN                     NaN                 NaN   
    39                     NaN                     NaN                 NaN   
    40                     NaN                     NaN                 NaN   
    41                     NaN                     NaN                 NaN   
    42                     NaN                     NaN                 NaN   
    43                     NaN                     NaN                 NaN   
    44                     NaN                     NaN                 NaN   
    45                     NaN                     NaN                 NaN   
    46                     NaN                     NaN                 NaN   
    47                     NaN                     NaN                 NaN   
    48                     NaN                     NaN                 NaN   
    49                     NaN                     NaN                 NaN   

        fossil_energy_per_capita  fossil_fuel_consumption  fossil_share_elec  \
    0                        NaN                      NaN             80.666   
    1                        NaN                      NaN             80.945   
    2                        NaN                      NaN             82.333   
    3                        NaN                      NaN             83.332   
    4                        NaN                      NaN             84.304   
    5                        NaN                      NaN             84.849   
    6                        NaN                      NaN             84.235   
    7                        NaN                      NaN             84.314   
    8                        NaN                      NaN             83.507   
    9                        NaN                      NaN             83.302   
    10                       NaN                      NaN             83.516   
    11                       NaN                      NaN             81.217   
    12                       NaN                      NaN             80.379   
    13                       NaN                      NaN             79.658   
    14                       NaN                      NaN             80.041   
    15                       NaN                      NaN             81.618   
    16                       NaN                      NaN             79.921   
    17                       NaN                      NaN             76.577   
    18                       NaN                      NaN             76.574   
    19                       NaN                      NaN             79.056   
    20                       NaN                      NaN             76.788   
    21                       NaN                      NaN             74.199   
    22                       NaN                      NaN             71.939   
    23                       NaN                      NaN             73.835   
    24                       NaN                      NaN             74.119   
    25                       NaN                      NaN             73.054   
    26                       NaN                      NaN                NaN   
    27                       NaN                      NaN                NaN   
    28                       NaN                      NaN                NaN   
    29                       NaN                      NaN                NaN   
    30                       NaN                      NaN                NaN   
    31                       NaN                      NaN                NaN   
    32                       NaN                      NaN                NaN   
    33                       NaN                      NaN                NaN   
    34                       NaN                      NaN                NaN   
    35                       NaN                      NaN                NaN   
    36                       NaN                      NaN                NaN   
    37                       NaN                      NaN                NaN   
    38                       NaN                      NaN                NaN   
    39                       NaN                      NaN                NaN   
    40                       NaN                      NaN                NaN   
    41                       NaN                      NaN                NaN   
    42                       NaN                      NaN                NaN   
    43                       NaN                      NaN                NaN   
    44                       NaN                      NaN                NaN   
    45                       NaN                      NaN                NaN   
    46                       NaN                      NaN                NaN   
    47                       NaN                      NaN                NaN   
    48                       NaN                      NaN                NaN   
    49                       NaN                      NaN                NaN   

        fossil_share_energy  gas_cons_change_pct  gas_cons_change_twh  \
    0                   NaN                  NaN                  NaN   
    1                   NaN                  NaN                  NaN   
    2                   NaN                  NaN                  NaN   
    3                   NaN                  NaN                  NaN   
    4                   NaN                  NaN                  NaN   
    5                   NaN                  NaN                  NaN   
    6                   NaN                  NaN                  NaN   
    7                   NaN                  NaN                  NaN   
    8                   NaN                  NaN                  NaN   
    9                   NaN                  NaN                  NaN   
    10                  NaN                  NaN                  NaN   
    11                  NaN                  NaN                  NaN   
    12                  NaN                  NaN                  NaN   
    13                  NaN                  NaN                  NaN   
    14                  NaN                  NaN                  NaN   
    15                  NaN                  NaN                  NaN   
    16                  NaN                  NaN                  NaN   
    17                  NaN                  NaN                  NaN   
    18                  NaN                  NaN                  NaN   
    19                  NaN                  NaN                  NaN   
    20                  NaN                  NaN                  NaN   
    21                  NaN                  NaN                  NaN   
    22                  NaN                  NaN                  NaN   
    23                  NaN                  NaN                  NaN   
    24                  NaN                  NaN                  NaN   
    25                  NaN                  NaN                  NaN   
    26                  NaN                  NaN                  NaN   
    27                  NaN                  NaN                  NaN   
    28                  NaN                  NaN                  NaN   
    29                  NaN                  NaN                  NaN   
    30                  NaN                  NaN                  NaN   
    31                  NaN                  NaN                  NaN   
    32                  NaN                  NaN                  NaN   
    33                  NaN                  NaN                  NaN   
    34                  NaN                  NaN                  NaN   
    35                  NaN                  NaN                  NaN   
    36                  NaN                  NaN                  NaN   
    37                  NaN                  NaN                  NaN   
    38                  NaN                  NaN                  NaN   
    39                  NaN                  NaN                  NaN   
    40                  NaN                  NaN                  NaN   
    41                  NaN                  NaN                  NaN   
    42                  NaN                  NaN                  NaN   
    43                  NaN                  NaN                  NaN   
    44                  NaN                  NaN                  NaN   
    45                  NaN                  NaN                  NaN   
    46                  NaN                  NaN                  NaN   
    47                  NaN                  NaN                  NaN   
    48                  NaN                  NaN                  NaN   
    49                  NaN                  NaN                  NaN   

        gas_consumption  gas_elec_per_capita  gas_electricity  \
    0               NaN                  NaN           164.26   
    1               NaN                  NaN           190.41   
    2               NaN                  NaN           208.92   
    3               NaN                  NaN           226.51   
    4               NaN                  NaN           244.16   
    5               NaN                  NaN           253.30   
    6               NaN                  NaN           262.67   
    7               NaN                  NaN           274.02   
    8               NaN                  NaN           293.09   
    9               NaN                  NaN           308.82   
    10              NaN                  NaN           327.23   
    11              NaN                  NaN           305.08   
    12              NaN                  NaN           335.14   
    13              NaN                  NaN           360.16   
    14              NaN                  NaN           373.23   
    15              NaN                  NaN           377.93   
    16              NaN                  NaN           379.77   
    17              NaN                  NaN           362.07   
    18              NaN                  NaN           361.94   
    19              NaN                  NaN           383.54   
    20              NaN                  NaN           335.29   
    21              NaN                  NaN           340.83   
    22              NaN                  NaN           355.25   
    23              NaN                  NaN           371.22   
    24              NaN                  NaN           385.68   
    25              NaN                  NaN           375.12   
    26              NaN                  NaN              NaN   
    27              NaN                  NaN              NaN   
    28              NaN                  NaN              NaN   
    29              NaN                  NaN              NaN   
    30              NaN                  NaN              NaN   
    31              NaN                  NaN              NaN   
    32              NaN                  NaN              NaN   
    33              NaN                  NaN              NaN   
    34              NaN                  NaN              NaN   
    35              NaN                  NaN              NaN   
    36              NaN                  NaN              NaN   
    37              NaN                  NaN              NaN   
    38              NaN                  NaN              NaN   
    39              NaN                  NaN              NaN   
    40              NaN                  NaN              NaN   
    41              NaN                  NaN              NaN   
    42              NaN                  NaN              NaN   
    43              NaN                  NaN              NaN   
    44              NaN                  NaN              NaN   
    45              NaN                  NaN              NaN   
    46              NaN                  NaN              NaN   
    47              NaN                  NaN              NaN   
    48              NaN                  NaN              NaN   
    49              NaN                  NaN              NaN   

        gas_energy_per_capita  gas_prod_change_pct  gas_prod_change_twh  \
    0                     NaN                  NaN                  NaN   
    1                     NaN                  NaN                  NaN   
    2                     NaN                  NaN                  NaN   
    3                     NaN                  NaN                  NaN   
    4                     NaN                  NaN                  NaN   
    5                     NaN                  NaN                  NaN   
    6                     NaN                  NaN                  NaN   
    7                     NaN                  NaN                  NaN   
    8                     NaN                  NaN                  NaN   
    9                     NaN                  NaN                  NaN   
    10                    NaN                  NaN                  NaN   
    11                    NaN                  NaN                  NaN   
    12                    NaN                  NaN                  NaN   
    13                    NaN                  NaN                  NaN   
    14                    NaN                  NaN                  NaN   
    15                    NaN                  NaN                  NaN   
    16                    NaN                  NaN                  NaN   
    17                    NaN                  NaN                  NaN   
    18                    NaN                  NaN                  NaN   
    19                    NaN                  NaN                  NaN   
    20                    NaN                  NaN                  NaN   
    21                    NaN                  NaN                  NaN   
    22                    NaN                  NaN                  NaN   
    23                    NaN                  NaN                  NaN   
    24                    NaN                  NaN                  NaN   
    25                    NaN                  NaN                  NaN   
    26                    NaN                  NaN                  NaN   
    27                    NaN                  NaN                  0.0   
    28                    NaN                  NaN                  0.0   
    29                    NaN                  NaN                  0.0   
    30                    NaN                  NaN                  0.0   
    31                    NaN                  NaN                  0.0   
    32                    NaN                  NaN                  0.0   
    33                    NaN                  NaN                  0.0   
    34                    NaN                  NaN                  0.0   
    35                    NaN                  NaN                  0.0   
    36                    NaN                  NaN                  0.0   
    37                    NaN                  NaN                  0.0   
    38                    NaN                  NaN                  0.0   
    39                    NaN                  NaN                  0.0   
    40                    NaN                  NaN                  0.0   
    41                    NaN                  NaN                  0.0   
    42                    NaN                  NaN                  0.0   
    43                    NaN                  NaN                  0.0   
    44                    NaN                  NaN                  0.0   
    45                    NaN                  NaN                  0.0   
    46                    NaN                  NaN                  0.0   
    47                    NaN                  NaN                  0.0   
    48                    NaN                  NaN                  0.0   
    49                    NaN                  NaN                  0.0   

        gas_prod_per_capita  gas_production  gas_share_elec  gas_share_energy  \
    0                   NaN             NaN          43.368               NaN   
    1                   NaN             NaN          47.004               NaN   
    2                   NaN             NaN          48.228               NaN   
    3                   NaN             NaN          49.424               NaN   
    4                   NaN             NaN          49.165               NaN   
    5                   NaN             NaN          48.462               NaN   
    6                   NaN             NaN          48.005               NaN   
    7                   NaN             NaN          47.328               NaN   
    8                   NaN             NaN          48.528               NaN   
    9                   NaN             NaN          49.445               NaN   
    10                  NaN             NaN          47.641               NaN   
    11                  NaN             NaN          42.545               NaN   
    12                  NaN             NaN          43.156               NaN   
    13                  NaN             NaN          44.097               NaN   
    14                  NaN             NaN          43.199               NaN   
    15                  NaN             NaN          41.658               NaN   
    16                  NaN             NaN          39.178               NaN   
    17                  NaN             NaN          35.924               NaN   
    18                  NaN             NaN          33.794               NaN   
    19                  NaN             NaN          34.178               NaN   
    20                  NaN             NaN          30.108               NaN   
    21                  NaN             NaN          29.461               NaN   
    22                  NaN             NaN          29.080               NaN   
    23                  NaN             NaN          29.170               NaN   
    24                  NaN             NaN          28.524               NaN   
    25                  NaN             NaN          27.384               NaN   
    26                  0.0             0.0             NaN               NaN   
    27                  0.0             0.0             NaN               NaN   
    28                  0.0             0.0             NaN               NaN   
    29                  0.0             0.0             NaN               NaN   
    30                  0.0             0.0             NaN               NaN   
    31                  0.0             0.0             NaN               NaN   
    32                  0.0             0.0             NaN               NaN   
    33                  0.0             0.0             NaN               NaN   
    34                  0.0             0.0             NaN               NaN   
    35                  0.0             0.0             NaN               NaN   
    36                  0.0             0.0             NaN               NaN   
    37                  0.0             0.0             NaN               NaN   
    38                  0.0             0.0             NaN               NaN   
    39                  0.0             0.0             NaN               NaN   
    40                  0.0             0.0             NaN               NaN   
    41                  0.0             0.0             NaN               NaN   
    42                  0.0             0.0             NaN               NaN   
    43                  0.0             0.0             NaN               NaN   
    44                  0.0             0.0             NaN               NaN   
    45                  0.0             0.0             NaN               NaN   
    46                  0.0             0.0             NaN               NaN   
    47                  0.0             0.0             NaN               NaN   
    48                  0.0             0.0             NaN               NaN   
    49                  0.0             0.0             NaN               NaN   

        greenhouse_gas_emissions  hydro_cons_change_pct  hydro_cons_change_twh  \
    0                     216.87                    NaN                    NaN   
    1                     231.01                    NaN                    NaN   
    2                     248.08                    NaN                    NaN   
    3                     264.45                    NaN                    NaN   
    4                     289.84                    NaN                    NaN   
    5                     305.90                    NaN                    NaN   
    6                     319.81                    NaN                    NaN   
    7                     340.56                    NaN                    NaN   
    8                     349.38                    NaN                    NaN   
    9                     361.99                    NaN                    NaN   
    10                    401.35                    NaN                    NaN   
    11                    414.38                    NaN                    NaN   
    12                    447.75                    NaN                    NaN   
    13                    467.96                    NaN                    NaN   
    14                    500.48                    NaN                    NaN   
    15                    539.62                    NaN                    NaN   
    16                    573.15                    NaN                    NaN   
    17                    576.41                    NaN                    NaN   
    18                    618.88                    NaN                    NaN   
    19                    670.69                    NaN                    NaN   
    20                    656.18                    NaN                    NaN   
    21                    661.06                    NaN                    NaN   
    22                    677.01                    NaN                    NaN   
    23                    723.78                    NaN                    NaN   
    24                    773.03                    NaN                    NaN   
    25                    773.98                    NaN                    NaN   
    26                       NaN                    NaN                    NaN   
    27                       NaN                    NaN                    NaN   
    28                       NaN                    NaN                    NaN   
    29                       NaN                    NaN                    NaN   
    30                       NaN                    NaN                    NaN   
    31                       NaN                    NaN                    NaN   
    32                       NaN                    NaN                    NaN   
    33                       NaN                    NaN                    NaN   
    34                       NaN                    NaN                    NaN   
    35                       NaN                    NaN                    NaN   
    36                       NaN                    NaN                    NaN   
    37                       NaN                    NaN                    NaN   
    38                       NaN                    NaN                    NaN   
    39                       NaN                    NaN                    NaN   
    40                       NaN                    NaN                    NaN   
    41                       NaN                    NaN                    NaN   
    42                       NaN                    NaN                    NaN   
    43                       NaN                    NaN                    NaN   
    44                       NaN                    NaN                    NaN   
    45                       NaN                    NaN                    NaN   
    46                       NaN                    NaN                    NaN   
    47                       NaN                    NaN                    NaN   
    48                       NaN                    NaN                    NaN   
    49                       NaN                    NaN                    NaN   

        hydro_consumption  hydro_elec_per_capita  hydro_electricity  \
    0                 NaN                    NaN              50.43   
    1                 NaN                    NaN              54.33   
    2                 NaN                    NaN              53.30   
    3                 NaN                    NaN              53.21   
    4                 NaN                    NaN              52.99   
    5                 NaN                    NaN              53.88   
    6                 NaN                    NaN              60.52   
    7                 NaN                    NaN              63.25   
    8                 NaN                    NaN              69.95   
    9                 NaN                    NaN              73.69   
    10                NaN                    NaN              80.07   
    11                NaN                    NaN              99.60   
    12                NaN                    NaN             115.26   
    13                NaN                    NaN             127.16   
    14                NaN                    NaN             130.81   
    15                NaN                    NaN             121.66   
    16                NaN                    NaN             144.13   
    17                NaN                    NaN             179.46   
    18                NaN                    NaN             187.37   
    19                NaN                    NaN             162.11   
    20                NaN                    NaN             177.40   
    21                NaN                    NaN             194.75   
    22                NaN                    NaN             225.39   
    23                NaN                    NaN             207.67   
    24                NaN                    NaN             221.40   
    25                NaN                    NaN             238.88   
    26                NaN                    NaN                NaN   
    27                NaN                    NaN                NaN   
    28                NaN                    NaN                NaN   
    29                NaN                    NaN                NaN   
    30                NaN                    NaN                NaN   
    31                NaN                    NaN                NaN   
    32                NaN                    NaN                NaN   
    33                NaN                    NaN                NaN   
    34                NaN                    NaN                NaN   
    35                NaN                    NaN                NaN   
    36                NaN                    NaN                NaN   
    37                NaN                    NaN                NaN   
    38                NaN                    NaN                NaN   
    39                NaN                    NaN                NaN   
    40                NaN                    NaN                NaN   
    41                NaN                    NaN                NaN   
    42                NaN                    NaN                NaN   
    43                NaN                    NaN                NaN   
    44                NaN                    NaN                NaN   
    45                NaN                    NaN                NaN   
    46                NaN                    NaN                NaN   
    47                NaN                    NaN                NaN   
    48                NaN                    NaN                NaN   
    49                NaN                    NaN                NaN   

        hydro_energy_per_capita  hydro_share_elec  hydro_share_energy  \
    0                       NaN            13.314                 NaN   
    1                       NaN            13.412                 NaN   
    2                       NaN            12.304                 NaN   
    3                       NaN            11.610                 NaN   
    4                       NaN            10.670                 NaN   
    5                       NaN            10.308                 NaN   
    6                       NaN            11.061                 NaN   
    7                       NaN            10.924                 NaN   
    8                       NaN            11.582                 NaN   
    9                       NaN            11.799                 NaN   
    10                      NaN            11.657                 NaN   
    11                      NaN            13.890                 NaN   
    12                      NaN            14.842                 NaN   
    13                      NaN            15.569                 NaN   
    14                      NaN            15.141                 NaN   
    15                      NaN            13.410                 NaN   
    16                      NaN            14.869                 NaN   
    17                      NaN            17.806                 NaN   
    18                      NaN            17.495                 NaN   
    19                      NaN            14.446                 NaN   
    20                      NaN            15.930                 NaN   
    21                      NaN            16.834                 NaN   
    22                      NaN            18.450                 NaN   
    23                      NaN            16.318                 NaN   
    24                      NaN            16.374                 NaN   
    25                      NaN            17.438                 NaN   
    26                      NaN               NaN                 NaN   
    27                      NaN               NaN                 NaN   
    28                      NaN               NaN                 NaN   
    29                      NaN               NaN                 NaN   
    30                      NaN               NaN                 NaN   
    31                      NaN               NaN                 NaN   
    32                      NaN               NaN                 NaN   
    33                      NaN               NaN                 NaN   
    34                      NaN               NaN                 NaN   
    35                      NaN               NaN                 NaN   
    36                      NaN               NaN                 NaN   
    37                      NaN               NaN                 NaN   
    38                      NaN               NaN                 NaN   
    39                      NaN               NaN                 NaN   
    40                      NaN               NaN                 NaN   
    41                      NaN               NaN                 NaN   
    42                      NaN               NaN                 NaN   
    43                      NaN               NaN                 NaN   
    44                      NaN               NaN                 NaN   
    45                      NaN               NaN                 NaN   
    46                      NaN               NaN                 NaN   
    47                      NaN               NaN                 NaN   
    48                      NaN               NaN                 NaN   
    49                      NaN               NaN                 NaN   

        low_carbon_cons_change_pct  low_carbon_cons_change_twh  \
    0                          NaN                         NaN   
    1                          NaN                         NaN   
    2                          NaN                         NaN   
    3                          NaN                         NaN   
    4                          NaN                         NaN   
    5                          NaN                         NaN   
    6                          NaN                         NaN   
    7                          NaN                         NaN   
    8                          NaN                         NaN   
    9                          NaN                         NaN   
    10                         NaN                         NaN   
    11                         NaN                         NaN   
    12                         NaN                         NaN   
    13                         NaN                         NaN   
    14                         NaN                         NaN   
    15                         NaN                         NaN   
    16                         NaN                         NaN   
    17                         NaN                         NaN   
    18                         NaN                         NaN   
    19                         NaN                         NaN   
    20                         NaN                         NaN   
    21                         NaN                         NaN   
    22                         NaN                         NaN   
    23                         NaN                         NaN   
    24                         NaN                         NaN   
    25                         NaN                         NaN   
    26                         NaN                         NaN   
    27                         NaN                         NaN   
    28                         NaN                         NaN   
    29                         NaN                         NaN   
    30                         NaN                         NaN   
    31                         NaN                         NaN   
    32                         NaN                         NaN   
    33                         NaN                         NaN   
    34                         NaN                         NaN   
    35                         NaN                         NaN   
    36                         NaN                         NaN   
    37                         NaN                         NaN   
    38                         NaN                         NaN   
    39                         NaN                         NaN   
    40                         NaN                         NaN   
    41                         NaN                         NaN   
    42                         NaN                         NaN   
    43                         NaN                         NaN   
    44                         NaN                         NaN   
    45                         NaN                         NaN   
    46                         NaN                         NaN   
    47                         NaN                         NaN   
    48                         NaN                         NaN   
    49                         NaN                         NaN   

        low_carbon_consumption  low_carbon_elec_per_capita  \
    0                      NaN                         NaN   
    1                      NaN                         NaN   
    2                      NaN                         NaN   
    3                      NaN                         NaN   
    4                      NaN                         NaN   
    5                      NaN                         NaN   
    6                      NaN                         NaN   
    7                      NaN                         NaN   
    8                      NaN                         NaN   
    9                      NaN                         NaN   
    10                     NaN                         NaN   
    11                     NaN                         NaN   
    12                     NaN                         NaN   
    13                     NaN                         NaN   
    14                     NaN                         NaN   
    15                     NaN                         NaN   
    16                     NaN                         NaN   
    17                     NaN                         NaN   
    18                     NaN                         NaN   
    19                     NaN                         NaN   
    20                     NaN                         NaN   
    21                     NaN                         NaN   
    22                     NaN                         NaN   
    23                     NaN                         NaN   
    24                     NaN                         NaN   
    25                     NaN                         NaN   
    26                     NaN                         NaN   
    27                     NaN                         NaN   
    28                     NaN                         NaN   
    29                     NaN                         NaN   
    30                     NaN                         NaN   
    31                     NaN                         NaN   
    32                     NaN                         NaN   
    33                     NaN                         NaN   
    34                     NaN                         NaN   
    35                     NaN                         NaN   
    36                     NaN                         NaN   
    37                     NaN                         NaN   
    38                     NaN                         NaN   
    39                     NaN                         NaN   
    40                     NaN                         NaN   
    41                     NaN                         NaN   
    42                     NaN                         NaN   
    43                     NaN                         NaN   
    44                     NaN                         NaN   
    45                     NaN                         NaN   
    46                     NaN                         NaN   
    47                     NaN                         NaN   
    48                     NaN                         NaN   
    49                     NaN                         NaN   

        low_carbon_electricity  low_carbon_energy_per_capita  \
    0                    73.23                           NaN   
    1                    77.19                           NaN   
    2                    76.53                           NaN   
    3                    76.39                           NaN   
    4                    77.95                           NaN   
    5                    79.19                           NaN   
    6                    86.26                           NaN   
    7                    90.82                           NaN   
    8                    99.61                           NaN   
    9                   104.29                           NaN   
    10                  113.22                           NaN   
    11                  134.69                           NaN   
    12                  152.37                           NaN   
    13                  166.14                           NaN   
    14                  172.44                           NaN   
    15                  166.77                           NaN   
    16                  194.63                           NaN   
    17                  236.08                           NaN   
    18                  250.90                           NaN   
    19                  235.03                           NaN   
    20                  258.50                           NaN   
    21                  298.49                           NaN   
    22                  342.80                           NaN   
    23                  332.98                           NaN   
    24                  349.94                           NaN   
    25                  369.12                           NaN   
    26                     NaN                           NaN   
    27                     NaN                           NaN   
    28                     NaN                           NaN   
    29                     NaN                           NaN   
    30                     NaN                           NaN   
    31                     NaN                           NaN   
    32                     NaN                           NaN   
    33                     NaN                           NaN   
    34                     NaN                           NaN   
    35                     NaN                           NaN   
    36                     NaN                           NaN   
    37                     NaN                           NaN   
    38                     NaN                           NaN   
    39                     NaN                           NaN   
    40                     NaN                           NaN   
    41                     NaN                           NaN   
    42                     NaN                           NaN   
    43                     NaN                           NaN   
    44                     NaN                           NaN   
    45                     NaN                           NaN   
    46                     NaN                           NaN   
    47                     NaN                           NaN   
    48                     NaN                           NaN   
    49                     NaN                           NaN   

        low_carbon_share_elec  low_carbon_share_energy  net_elec_imports  \
    0                  19.334                      NaN               NaN   
    1                  19.055                      NaN               NaN   
    2                  17.667                      NaN               NaN   
    3                  16.668                      NaN               NaN   
    4                  15.696                      NaN               NaN   
    5                  15.151                      NaN               NaN   
    6                  15.765                      NaN               NaN   
    7                  15.686                      NaN               NaN   
    8                  16.493                      NaN               NaN   
    9                  16.698                      NaN               NaN   
    10                 16.484                      NaN               NaN   
    11                 18.783                      NaN               NaN   
    12                 19.621                      NaN               NaN   
    13                 20.342                      NaN               NaN   
    14                 19.959                      NaN               NaN   
    15                 18.382                      NaN               NaN   
    16                 20.079                      NaN               NaN   
    17                 23.423                      NaN               NaN   
    18                 23.426                      NaN               NaN   
    19                 20.944                      NaN               NaN   
    20                 23.212                      NaN               NaN   
    21                 25.801                      NaN               NaN   
    22                 28.061                      NaN               NaN   
    23                 26.165                      NaN               NaN   
    24                 25.881                      NaN               NaN   
    25                 26.946                      NaN               NaN   
    26                    NaN                      NaN               NaN   
    27                    NaN                      NaN               NaN   
    28                    NaN                      NaN               NaN   
    29                    NaN                      NaN               NaN   
    30                    NaN                      NaN               NaN   
    31                    NaN                      NaN               NaN   
    32                    NaN                      NaN               NaN   
    33                    NaN                      NaN               NaN   
    34                    NaN                      NaN               NaN   
    35                    NaN                      NaN               NaN   
    36                    NaN                      NaN               NaN   
    37                    NaN                      NaN               NaN   
    38                    NaN                      NaN               NaN   
    39                    NaN                      NaN               NaN   
    40                    NaN                      NaN               NaN   
    41                    NaN                      NaN               NaN   
    42                    NaN                      NaN               NaN   
    43                    NaN                      NaN               NaN   
    44                    NaN                      NaN               NaN   
    45                    NaN                      NaN               NaN   
    46                    NaN                      NaN               NaN   
    47                    NaN                      NaN               NaN   
    48                    NaN                      NaN               NaN   
    49                    NaN                      NaN               NaN   

        net_elec_imports_share_demand  nuclear_cons_change_pct  \
    0                             NaN                      NaN   
    1                             NaN                      NaN   
    2                             NaN                      NaN   
    3                             NaN                      NaN   
    4                             NaN                      NaN   
    5                             NaN                      NaN   
    6                             NaN                      NaN   
    7                             NaN                      NaN   
    8                             NaN                      NaN   
    9                             NaN                      NaN   
    10                            NaN                      NaN   
    11                            NaN                      NaN   
    12                            NaN                      NaN   
    13                            NaN                      NaN   
    14                            NaN                      NaN   
    15                            NaN                      NaN   
    16                            NaN                      NaN   
    17                            NaN                      NaN   
    18                            NaN                      NaN   
    19                            NaN                      NaN   
    20                            NaN                      NaN   
    21                            NaN                      NaN   
    22                            NaN                      NaN   
    23                            NaN                      NaN   
    24                            NaN                      NaN   
    25                            NaN                      NaN   
    26                            NaN                      NaN   
    27                            NaN                      NaN   
    28                            NaN                      NaN   
    29                            NaN                      NaN   
    30                            NaN                      NaN   
    31                            NaN                      NaN   
    32                            NaN                      NaN   
    33                            NaN                      NaN   
    34                            NaN                      NaN   
    35                            NaN                      NaN   
    36                            NaN                      NaN   
    37                            NaN                      NaN   
    38                            NaN                      NaN   
    39                            NaN                      NaN   
    40                            NaN                      NaN   
    41                            NaN                      NaN   
    42                            NaN                      NaN   
    43                            NaN                      NaN   
    44                            NaN                      NaN   
    45                            NaN                      NaN   
    46                            NaN                      NaN   
    47                            NaN                      NaN   
    48                            NaN                      NaN   
    49                            NaN                      NaN   

        nuclear_cons_change_twh  nuclear_consumption  nuclear_elec_per_capita  \
    0                       NaN                  NaN                      NaN   
    1                       NaN                  NaN                      NaN   
    2                       NaN                  NaN                      NaN   
    3                       NaN                  NaN                      NaN   
    4                       NaN                  NaN                      NaN   
    5                       NaN                  NaN                      NaN   
    6                       NaN                  NaN                      NaN   
    7                       NaN                  NaN                      NaN   
    8                       NaN                  NaN                      NaN   
    9                       NaN                  NaN                      NaN   
    10                      NaN                  NaN                      NaN   
    11                      NaN                  NaN                      NaN   
    12                      NaN                  NaN                      NaN   
    13                      NaN                  NaN                      NaN   
    14                      NaN                  NaN                      NaN   
    15                      NaN                  NaN                      NaN   
    16                      NaN                  NaN                      NaN   
    17                      NaN                  NaN                      NaN   
    18                      NaN                  NaN                      NaN   
    19                      NaN                  NaN                      NaN   
    20                      NaN                  NaN                      NaN   
    21                      NaN                  NaN                      NaN   
    22                      NaN                  NaN                      NaN   
    23                      NaN                  NaN                      NaN   
    24                      NaN                  NaN                      NaN   
    25                      NaN                  NaN                      NaN   
    26                      NaN                  NaN                      NaN   
    27                      NaN                  NaN                      NaN   
    28                      NaN                  NaN                      NaN   
    29                      NaN                  NaN                      NaN   
    30                      NaN                  NaN                      NaN   
    31                      NaN                  NaN                      NaN   
    32                      NaN                  NaN                      NaN   
    33                      NaN                  NaN                      NaN   
    34                      NaN                  NaN                      NaN   
    35                      NaN                  NaN                      NaN   
    36                      NaN                  NaN                      NaN   
    37                      NaN                  NaN                      NaN   
    38                      NaN                  NaN                      NaN   
    39                      NaN                  NaN                      NaN   
    40                      NaN                  NaN                      NaN   
    41                      NaN                  NaN                      NaN   
    42                      NaN                  NaN                      NaN   
    43                      NaN                  NaN                      NaN   
    44                      NaN                  NaN                      NaN   
    45                      NaN                  NaN                      NaN   
    46                      NaN                  NaN                      NaN   
    47                      NaN                  NaN                      NaN   
    48                      NaN                  NaN                      NaN   
    49                      NaN                  NaN                      NaN   

        nuclear_electricity  nuclear_energy_per_capita  nuclear_share_elec  \
    0                   0.0                        NaN                 0.0   
    1                   0.0                        NaN                 0.0   
    2                   0.0                        NaN                 0.0   
    3                   0.0                        NaN                 0.0   
    4                   0.0                        NaN                 0.0   
    5                   0.0                        NaN                 0.0   
    6                   0.0                        NaN                 0.0   
    7                   0.0                        NaN                 0.0   
    8                   0.0                        NaN                 0.0   
    9                   0.0                        NaN                 0.0   
    10                  0.0                        NaN                 0.0   
    11                  0.0                        NaN                 0.0   
    12                  0.0                        NaN                 0.0   
    13                  0.0                        NaN                 0.0   
    14                  0.0                        NaN                 0.0   
    15                  0.0                        NaN                 0.0   
    16                  0.0                        NaN                 0.0   
    17                  0.0                        NaN                 0.0   
    18                  0.0                        NaN                 0.0   
    19                  0.0                        NaN                 0.0   
    20                  0.0                        NaN                 0.0   
    21                  0.0                        NaN                 0.0   
    22                  0.0                        NaN                 0.0   
    23                  0.0                        NaN                 0.0   
    24                  0.0                        NaN                 0.0   
    25                  0.0                        NaN                 0.0   
    26                  NaN                        NaN                 NaN   
    27                  NaN                        NaN                 NaN   
    28                  NaN                        NaN                 NaN   
    29                  NaN                        NaN                 NaN   
    30                  NaN                        NaN                 NaN   
    31                  NaN                        NaN                 NaN   
    32                  NaN                        NaN                 NaN   
    33                  NaN                        NaN                 NaN   
    34                  NaN                        NaN                 NaN   
    35                  NaN                        NaN                 NaN   
    36                  NaN                        NaN                 NaN   
    37                  NaN                        NaN                 NaN   
    38                  NaN                        NaN                 NaN   
    39                  NaN                        NaN                 NaN   
    40                  NaN                        NaN                 NaN   
    41                  NaN                        NaN                 NaN   
    42                  NaN                        NaN                 NaN   
    43                  NaN                        NaN                 NaN   
    44                  NaN                        NaN                 NaN   
    45                  NaN                        NaN                 NaN   
    46                  NaN                        NaN                 NaN   
    47                  NaN                        NaN                 NaN   
    48                  NaN                        NaN                 NaN   
    49                  NaN                        NaN                 NaN   

        nuclear_share_energy  oil_cons_change_pct  oil_cons_change_twh  \
    0                    NaN                  NaN                  NaN   
    1                    NaN                  NaN                  NaN   
    2                    NaN                  NaN                  NaN   
    3                    NaN                  NaN                  NaN   
    4                    NaN                  NaN                  NaN   
    5                    NaN                  NaN                  NaN   
    6                    NaN                  NaN                  NaN   
    7                    NaN                  NaN                  NaN   
    8                    NaN                  NaN                  NaN   
    9                    NaN                  NaN                  NaN   
    10                   NaN                  NaN                  NaN   
    11                   NaN                  NaN                  NaN   
    12                   NaN                  NaN                  NaN   
    13                   NaN                  NaN                  NaN   
    14                   NaN                  NaN                  NaN   
    15                   NaN                  NaN                  NaN   
    16                   NaN                  NaN                  NaN   
    17                   NaN                  NaN                  NaN   
    18                   NaN                  NaN                  NaN   
    19                   NaN                  NaN                  NaN   
    20                   NaN                  NaN                  NaN   
    21                   NaN                  NaN                  NaN   
    22                   NaN                  NaN                  NaN   
    23                   NaN                  NaN                  NaN   
    24                   NaN                  NaN                  NaN   
    25                   NaN                  NaN                  NaN   
    26                   NaN                  NaN                  NaN   
    27                   NaN                  NaN                  NaN   
    28                   NaN                  NaN                  NaN   
    29                   NaN                  NaN                  NaN   
    30                   NaN                  NaN                  NaN   
    31                   NaN                  NaN                  NaN   
    32                   NaN                  NaN                  NaN   
    33                   NaN                  NaN                  NaN   
    34                   NaN                  NaN                  NaN   
    35                   NaN                  NaN                  NaN   
    36                   NaN                  NaN                  NaN   
    37                   NaN                  NaN                  NaN   
    38                   NaN                  NaN                  NaN   
    39                   NaN                  NaN                  NaN   
    40                   NaN                  NaN                  NaN   
    41                   NaN                  NaN                  NaN   
    42                   NaN                  NaN                  NaN   
    43                   NaN                  NaN                  NaN   
    44                   NaN                  NaN                  NaN   
    45                   NaN                  NaN                  NaN   
    46                   NaN                  NaN                  NaN   
    47                   NaN                  NaN                  NaN   
    48                   NaN                  NaN                  NaN   
    49                   NaN                  NaN                  NaN   

        oil_consumption  oil_elec_per_capita  oil_electricity  \
    0               NaN                  NaN            65.24   
    1               NaN                  NaN            51.23   
    2               NaN                  NaN            54.31   
    3               NaN                  NaN            53.39   
    4               NaN                  NaN            59.49   
    5               NaN                  NaN            65.66   
    6               NaN                  NaN            60.16   
    7               NaN                  NaN            58.44   
    8               NaN                  NaN            59.23   
    9               NaN                  NaN            48.67   
    10              NaN                  NaN            58.92   
    11              NaN                  NaN            66.12   
    12              NaN                  NaN            46.37   
    13              NaN                  NaN            33.34   
    14              NaN                  NaN            35.76   
    15              NaN                  NaN            41.39   
    16              NaN                  NaN            30.67   
    17              NaN                  NaN            26.03   
    18              NaN                  NaN            24.18   
    19              NaN                  NaN            20.31   
    20              NaN                  NaN            14.07   
    21              NaN                  NaN            12.72   
    22              NaN                  NaN            15.22   
    23              NaN                  NaN            13.48   
    24              NaN                  NaN            12.89   
    25              NaN                  NaN            15.18   
    26              NaN                  NaN              NaN   
    27              NaN                  NaN              NaN   
    28              NaN                  NaN              NaN   
    29              NaN                  NaN              NaN   
    30              NaN                  NaN              NaN   
    31              NaN                  NaN              NaN   
    32              NaN                  NaN              NaN   
    33              NaN                  NaN              NaN   
    34              NaN                  NaN              NaN   
    35              NaN                  NaN              NaN   
    36              NaN                  NaN              NaN   
    37              NaN                  NaN              NaN   
    38              NaN                  NaN              NaN   
    39              NaN                  NaN              NaN   
    40              NaN                  NaN              NaN   
    41              NaN                  NaN              NaN   
    42              NaN                  NaN              NaN   
    43              NaN                  NaN              NaN   
    44              NaN                  NaN              NaN   
    45              NaN                  NaN              NaN   
    46              NaN                  NaN              NaN   
    47              NaN                  NaN              NaN   
    48              NaN                  NaN              NaN   
    49              NaN                  NaN              NaN   

        oil_energy_per_capita  oil_prod_change_pct  oil_prod_change_twh  \
    0                     NaN                  NaN                  NaN   
    1                     NaN                  NaN                  NaN   
    2                     NaN                  NaN                  NaN   
    3                     NaN                  NaN                  NaN   
    4                     NaN                  NaN                  NaN   
    5                     NaN                  NaN                  NaN   
    6                     NaN                  NaN                  NaN   
    7                     NaN                  NaN                  NaN   
    8                     NaN                  NaN                  NaN   
    9                     NaN                  NaN                  NaN   
    10                    NaN                  NaN                  NaN   
    11                    NaN                  NaN                  NaN   
    12                    NaN                  NaN                  NaN   
    13                    NaN                  NaN                  NaN   
    14                    NaN                  NaN                  NaN   
    15                    NaN                  NaN                  NaN   
    16                    NaN                  NaN                  NaN   
    17                    NaN                  NaN                  NaN   
    18                    NaN                  NaN                  NaN   
    19                    NaN                  NaN                  NaN   
    20                    NaN                  NaN                  NaN   
    21                    NaN                  NaN                  NaN   
    22                    NaN                  NaN                  NaN   
    23                    NaN                  NaN                  NaN   
    24                    NaN                  NaN                  NaN   
    25                    NaN                  NaN                  NaN   
    26                    NaN                  NaN                  NaN   
    27                    NaN                  NaN                  NaN   
    28                    NaN                  NaN                  NaN   
    29                    NaN                  NaN                  NaN   
    30                    NaN                  NaN                  NaN   
    31                    NaN                  NaN                  NaN   
    32                    NaN                  NaN                  NaN   
    33                    NaN                  NaN                  NaN   
    34                    NaN                  NaN                  NaN   
    35                    NaN                  NaN                  NaN   
    36                    NaN                  NaN                  NaN   
    37                    NaN                  NaN                  NaN   
    38                    NaN                  NaN                  NaN   
    39                    NaN                  NaN                  NaN   
    40                    NaN                  NaN                  NaN   
    41                    NaN                  NaN                  NaN   
    42                    NaN                  NaN                  NaN   
    43                    NaN                  NaN                  NaN   
    44                    NaN                  NaN                  NaN   
    45                    NaN                  NaN                  NaN   
    46                    NaN                  NaN                  NaN   
    47                    NaN                  NaN                  NaN   
    48                    NaN                  NaN                  NaN   
    49                    NaN                  NaN                  NaN   

        oil_prod_per_capita  oil_production  oil_share_elec  oil_share_energy  \
    0                   NaN             NaN          17.225               NaN   
    1                   NaN             NaN          12.647               NaN   
    2                   NaN             NaN          12.537               NaN   
    3                   NaN             NaN          11.650               NaN   
    4                   NaN             NaN          11.979               NaN   
    5                   NaN             NaN          12.562               NaN   
    6                   NaN             NaN          10.995               NaN   
    7                   NaN             NaN          10.094               NaN   
    8                   NaN             NaN           9.807               NaN   
    9                   NaN             NaN           7.793               NaN   
    10                  NaN             NaN           8.578               NaN   
    11                  NaN             NaN           9.221               NaN   
    12                  NaN             NaN           5.971               NaN   
    13                  NaN             NaN           4.082               NaN   
    14                  NaN             NaN           4.139               NaN   
    15                  NaN             NaN           4.562               NaN   
    16                  NaN             NaN           3.164               NaN   
    17                  NaN             NaN           2.583               NaN   
    18                  NaN             NaN           2.258               NaN   
    19                  NaN             NaN           1.810               NaN   
    20                  NaN             NaN           1.263               NaN   
    21                  NaN             NaN           1.099               NaN   
    22                  NaN             NaN           1.246               NaN   
    23                  NaN             NaN           1.059               NaN   
    24                  NaN             NaN           0.953               NaN   
    25                  NaN             NaN           1.108               NaN   
    26                  NaN             NaN             NaN               NaN   
    27                  NaN             NaN             NaN               NaN   
    28                  NaN             NaN             NaN               NaN   
    29                  NaN             NaN             NaN               NaN   
    30                  NaN             NaN             NaN               NaN   
    31                  NaN             NaN             NaN               NaN   
    32                  NaN             NaN             NaN               NaN   
    33                  NaN             NaN             NaN               NaN   
    34                  NaN             NaN             NaN               NaN   
    35                  NaN             NaN             NaN               NaN   
    36                  NaN             NaN             NaN               NaN   
    37                  NaN             NaN             NaN               NaN   
    38                  NaN             NaN             NaN               NaN   
    39                  NaN             NaN             NaN               NaN   
    40                  NaN             NaN             NaN               NaN   
    41                  NaN             NaN             NaN               NaN   
    42                  NaN             NaN             NaN               NaN   
    43                  NaN             NaN             NaN               NaN   
    44                  NaN             NaN             NaN               NaN   
    45                  NaN             NaN             NaN               NaN   
    46                  NaN             NaN             NaN               NaN   
    47                  NaN             NaN             NaN               NaN   
    48                  NaN             NaN             NaN               NaN   
    49                  NaN             NaN             NaN               NaN   

        other_renewable_consumption  other_renewable_electricity  \
    0                           NaN                        22.80   
    1                           NaN                        22.86   
    2                           NaN                        23.23   
    3                           NaN                        23.18   
    4                           NaN                        24.96   
    5                           NaN                        25.29   
    6                           NaN                        25.65   
    7                           NaN                        27.47   
    8                           NaN                        29.56   
    9                           NaN                        30.49   
    10                          NaN                        32.98   
    11                          NaN                        34.86   
    12                          NaN                        36.45   
    13                          NaN                        37.06   
    14                          NaN                        38.80   
    15                          NaN                        41.07   
    16                          NaN                        43.80   
    17                          NaN                        47.77   
    18                          NaN                        53.28   
    19                          NaN                        53.80   
    20                          NaN                        55.30   
    21                          NaN                        58.88   
    22                          NaN                        66.51   
    23                          NaN                        69.60   
    24                          NaN                        69.03   
    25                          NaN                        64.18   
    26                          NaN                          NaN   
    27                          NaN                          NaN   
    28                          NaN                          NaN   
    29                          NaN                          NaN   
    30                          NaN                          NaN   
    31                          NaN                          NaN   
    32                          NaN                          NaN   
    33                          NaN                          NaN   
    34                          NaN                          NaN   
    35                          NaN                          NaN   
    36                          NaN                          NaN   
    37                          NaN                          NaN   
    38                          NaN                          NaN   
    39                          NaN                          NaN   
    40                          NaN                          NaN   
    41                          NaN                          NaN   
    42                          NaN                          NaN   
    43                          NaN                          NaN   
    44                          NaN                          NaN   
    45                          NaN                          NaN   
    46                          NaN                          NaN   
    47                          NaN                          NaN   
    48                          NaN                          NaN   
    49                          NaN                          NaN   

        other_renewable_exc_biofuel_electricity  other_renewables_cons_change_pct  \
    0                                     16.93                               NaN   
    1                                     16.40                               NaN   
    2                                     16.61                               NaN   
    3                                     15.74                               NaN   
    4                                     16.57                               NaN   
    5                                     16.50                               NaN   
    6                                     17.13                               NaN   
    7                                     17.24                               NaN   
    8                                     19.03                               NaN   
    9                                     19.62                               NaN   
    10                                    19.29                               NaN   
    11                                    19.33                               NaN   
    12                                    19.69                               NaN   
    13                                    19.03                               NaN   
    14                                    20.37                               NaN   
    15                                    21.10                               NaN   
    16                                    21.73                               NaN   
    17                                    23.33                               NaN   
    18                                    24.77                               NaN   
    19                                    24.80                               NaN   
    20                                    26.33                               NaN   
    21                                    25.93                               NaN   
    22                                    27.12                               NaN   
    23                                    27.37                               NaN   
    24                                    27.20                               NaN   
    25                                    26.79                               NaN   
    26                                      NaN                               NaN   
    27                                      NaN                               NaN   
    28                                      NaN                               NaN   
    29                                      NaN                               NaN   
    30                                      NaN                               NaN   
    31                                      NaN                               NaN   
    32                                      NaN                               NaN   
    33                                      NaN                               NaN   
    34                                      NaN                               NaN   
    35                                      NaN                               NaN   
    36                                      NaN                               NaN   
    37                                      NaN                               NaN   
    38                                      NaN                               NaN   
    39                                      NaN                               NaN   
    40                                      NaN                               NaN   
    41                                      NaN                               NaN   
    42                                      NaN                               NaN   
    43                                      NaN                               NaN   
    44                                      NaN                               NaN   
    45                                      NaN                               NaN   
    46                                      NaN                               NaN   
    47                                      NaN                               NaN   
    48                                      NaN                               NaN   
    49                                      NaN                               NaN   

        other_renewables_cons_change_twh  other_renewables_elec_per_capita  \
    0                                NaN                               NaN   
    1                                NaN                               NaN   
    2                                NaN                               NaN   
    3                                NaN                               NaN   
    4                                NaN                               NaN   
    5                                NaN                               NaN   
    6                                NaN                               NaN   
    7                                NaN                               NaN   
    8                                NaN                               NaN   
    9                                NaN                               NaN   
    10                               NaN                               NaN   
    11                               NaN                               NaN   
    12                               NaN                               NaN   
    13                               NaN                               NaN   
    14                               NaN                               NaN   
    15                               NaN                               NaN   
    16                               NaN                               NaN   
    17                               NaN                               NaN   
    18                               NaN                               NaN   
    19                               NaN                               NaN   
    20                               NaN                               NaN   
    21                               NaN                               NaN   
    22                               NaN                               NaN   
    23                               NaN                               NaN   
    24                               NaN                               NaN   
    25                               NaN                               NaN   
    26                               NaN                               NaN   
    27                               NaN                               NaN   
    28                               NaN                               NaN   
    29                               NaN                               NaN   
    30                               NaN                               NaN   
    31                               NaN                               NaN   
    32                               NaN                               NaN   
    33                               NaN                               NaN   
    34                               NaN                               NaN   
    35                               NaN                               NaN   
    36                               NaN                               NaN   
    37                               NaN                               NaN   
    38                               NaN                               NaN   
    39                               NaN                               NaN   
    40                               NaN                               NaN   
    41                               NaN                               NaN   
    42                               NaN                               NaN   
    43                               NaN                               NaN   
    44                               NaN                               NaN   
    45                               NaN                               NaN   
    46                               NaN                               NaN   
    47                               NaN                               NaN   
    48                               NaN                               NaN   
    49                               NaN                               NaN   

        other_renewables_elec_per_capita_exc_biofuel  \
    0                                            NaN   
    1                                            NaN   
    2                                            NaN   
    3                                            NaN   
    4                                            NaN   
    5                                            NaN   
    6                                            NaN   
    7                                            NaN   
    8                                            NaN   
    9                                            NaN   
    10                                           NaN   
    11                                           NaN   
    12                                           NaN   
    13                                           NaN   
    14                                           NaN   
    15                                           NaN   
    16                                           NaN   
    17                                           NaN   
    18                                           NaN   
    19                                           NaN   
    20                                           NaN   
    21                                           NaN   
    22                                           NaN   
    23                                           NaN   
    24                                           NaN   
    25                                           NaN   
    26                                           NaN   
    27                                           NaN   
    28                                           NaN   
    29                                           NaN   
    30                                           NaN   
    31                                           NaN   
    32                                           NaN   
    33                                           NaN   
    34                                           NaN   
    35                                           NaN   
    36                                           NaN   
    37                                           NaN   
    38                                           NaN   
    39                                           NaN   
    40                                           NaN   
    41                                           NaN   
    42                                           NaN   
    43                                           NaN   
    44                                           NaN   
    45                                           NaN   
    46                                           NaN   
    47                                           NaN   
    48                                           NaN   
    49                                           NaN   

        other_renewables_energy_per_capita  other_renewables_share_elec  \
    0                                  NaN                        6.020   
    1                                  NaN                        5.643   
    2                                  NaN                        5.363   
    3                                  NaN                        5.058   
    4                                  NaN                        5.026   
    5                                  NaN                        4.839   
    6                                  NaN                        4.688   
    7                                  NaN                        4.745   
    8                                  NaN                        4.894   
    9                                  NaN                        4.882   
    10                                 NaN                        4.802   
    11                                 NaN                        4.861   
    12                                 NaN                        4.694   
    13                                 NaN                        4.538   
    14                                 NaN                        4.491   
    15                                 NaN                        4.527   
    16                                 NaN                        4.519   
    17                                 NaN                        4.740   
    18                                 NaN                        4.975   
    19                                 NaN                        4.794   
    20                                 NaN                        4.966   
    21                                 NaN                        5.090   
    22                                 NaN                        5.444   
    23                                 NaN                        5.469   
    24                                 NaN                        5.105   
    25                                 NaN                        4.685   
    26                                 NaN                          NaN   
    27                                 NaN                          NaN   
    28                                 NaN                          NaN   
    29                                 NaN                          NaN   
    30                                 NaN                          NaN   
    31                                 NaN                          NaN   
    32                                 NaN                          NaN   
    33                                 NaN                          NaN   
    34                                 NaN                          NaN   
    35                                 NaN                          NaN   
    36                                 NaN                          NaN   
    37                                 NaN                          NaN   
    38                                 NaN                          NaN   
    39                                 NaN                          NaN   
    40                                 NaN                          NaN   
    41                                 NaN                          NaN   
    42                                 NaN                          NaN   
    43                                 NaN                          NaN   
    44                                 NaN                          NaN   
    45                                 NaN                          NaN   
    46                                 NaN                          NaN   
    47                                 NaN                          NaN   
    48                                 NaN                          NaN   
    49                                 NaN                          NaN   

        other_renewables_share_elec_exc_biofuel  other_renewables_share_energy  \
    0                                     4.470                            NaN   
    1                                     4.048                            NaN   
    2                                     3.834                            NaN   
    3                                     3.434                            NaN   
    4                                     3.337                            NaN   
    5                                     3.157                            NaN   
    6                                     3.131                            NaN   
    7                                     2.978                            NaN   
    8                                     3.151                            NaN   
    9                                     3.141                            NaN   
    10                                    2.808                            NaN   
    11                                    2.696                            NaN   
    12                                    2.536                            NaN   
    13                                    2.330                            NaN   
    14                                    2.358                            NaN   
    15                                    2.326                            NaN   
    16                                    2.242                            NaN   
    17                                    2.315                            NaN   
    18                                    2.313                            NaN   
    19                                    2.210                            NaN   
    20                                    2.364                            NaN   
    21                                    2.241                            NaN   
    22                                    2.220                            NaN   
    23                                    2.151                            NaN   
    24                                    2.012                            NaN   
    25                                    1.956                            NaN   
    26                                      NaN                            NaN   
    27                                      NaN                            NaN   
    28                                      NaN                            NaN   
    29                                      NaN                            NaN   
    30                                      NaN                            NaN   
    31                                      NaN                            NaN   
    32                                      NaN                            NaN   
    33                                      NaN                            NaN   
    34                                      NaN                            NaN   
    35                                      NaN                            NaN   
    36                                      NaN                            NaN   
    37                                      NaN                            NaN   
    38                                      NaN                            NaN   
    39                                      NaN                            NaN   
    40                                      NaN                            NaN   
    41                                      NaN                            NaN   
    42                                      NaN                            NaN   
    43                                      NaN                            NaN   
    44                                      NaN                            NaN   
    45                                      NaN                            NaN   
    46                                      NaN                            NaN   
    47                                      NaN                            NaN   
    48                                      NaN                            NaN   
    49                                      NaN                            NaN   

        per_capita_electricity  primary_energy_consumption  \
    0                      NaN                         NaN   
    1                      NaN                         NaN   
    2                      NaN                         NaN   
    3                      NaN                         NaN   
    4                      NaN                         NaN   
    5                      NaN                         NaN   
    6                      NaN                         NaN   
    7                      NaN                         NaN   
    8                      NaN                         NaN   
    9                      NaN                         NaN   
    10                     NaN                         NaN   
    11                     NaN                         NaN   
    12                     NaN                         NaN   
    13                     NaN                         NaN   
    14                     NaN                         NaN   
    15                     NaN                         NaN   
    16                     NaN                         NaN   
    17                     NaN                         NaN   
    18                     NaN                         NaN   
    19                     NaN                         NaN   
    20                     NaN                         NaN   
    21                     NaN                         NaN   
    22                     NaN                         NaN   
    23                     NaN                         NaN   
    24                     NaN                         NaN   
    25                     NaN                         NaN   
    26                     NaN                         NaN   
    27                     NaN                         NaN   
    28                     NaN                         NaN   
    29                     NaN                         NaN   
    30                     NaN                         NaN   
    31                     NaN                         NaN   
    32                     NaN                         NaN   
    33                     NaN                         NaN   
    34                     NaN                         NaN   
    35                     NaN                         NaN   
    36                     NaN                         NaN   
    37                     NaN                         NaN   
    38                     NaN                         NaN   
    39                     NaN                         NaN   
    40                     NaN                         NaN   
    41                     NaN                         NaN   
    42                     NaN                         NaN   
    43                     NaN                         NaN   
    44                     NaN                         NaN   
    45                     NaN                         NaN   
    46                     NaN                         NaN   
    47                     NaN                         NaN   
    48                     NaN                         NaN   
    49                     NaN                         NaN   

        renewables_cons_change_pct  renewables_cons_change_twh  \
    0                          NaN                         NaN   
    1                          NaN                         NaN   
    2                          NaN                         NaN   
    3                          NaN                         NaN   
    4                          NaN                         NaN   
    5                          NaN                         NaN   
    6                          NaN                         NaN   
    7                          NaN                         NaN   
    8                          NaN                         NaN   
    9                          NaN                         NaN   
    10                         NaN                         NaN   
    11                         NaN                         NaN   
    12                         NaN                         NaN   
    13                         NaN                         NaN   
    14                         NaN                         NaN   
    15                         NaN                         NaN   
    16                         NaN                         NaN   
    17                         NaN                         NaN   
    18                         NaN                         NaN   
    19                         NaN                         NaN   
    20                         NaN                         NaN   
    21                         NaN                         NaN   
    22                         NaN                         NaN   
    23                         NaN                         NaN   
    24                         NaN                         NaN   
    25                         NaN                         NaN   
    26                         NaN                         NaN   
    27                         NaN                         NaN   
    28                         NaN                         NaN   
    29                         NaN                         NaN   
    30                         NaN                         NaN   
    31                         NaN                         NaN   
    32                         NaN                         NaN   
    33                         NaN                         NaN   
    34                         NaN                         NaN   
    35                         NaN                         NaN   
    36                         NaN                         NaN   
    37                         NaN                         NaN   
    38                         NaN                         NaN   
    39                         NaN                         NaN   
    40                         NaN                         NaN   
    41                         NaN                         NaN   
    42                         NaN                         NaN   
    43                         NaN                         NaN   
    44                         NaN                         NaN   
    45                         NaN                         NaN   
    46                         NaN                         NaN   
    47                         NaN                         NaN   
    48                         NaN                         NaN   
    49                         NaN                         NaN   

        renewables_consumption  renewables_elec_per_capita  \
    0                      NaN                         NaN   
    1                      NaN                         NaN   
    2                      NaN                         NaN   
    3                      NaN                         NaN   
    4                      NaN                         NaN   
    5                      NaN                         NaN   
    6                      NaN                         NaN   
    7                      NaN                         NaN   
    8                      NaN                         NaN   
    9                      NaN                         NaN   
    10                     NaN                         NaN   
    11                     NaN                         NaN   
    12                     NaN                         NaN   
    13                     NaN                         NaN   
    14                     NaN                         NaN   
    15                     NaN                         NaN   
    16                     NaN                         NaN   
    17                     NaN                         NaN   
    18                     NaN                         NaN   
    19                     NaN                         NaN   
    20                     NaN                         NaN   
    21                     NaN                         NaN   
    22                     NaN                         NaN   
    23                     NaN                         NaN   
    24                     NaN                         NaN   
    25                     NaN                         NaN   
    26                     NaN                         NaN   
    27                     NaN                         NaN   
    28                     NaN                         NaN   
    29                     NaN                         NaN   
    30                     NaN                         NaN   
    31                     NaN                         NaN   
    32                     NaN                         NaN   
    33                     NaN                         NaN   
    34                     NaN                         NaN   
    35                     NaN                         NaN   
    36                     NaN                         NaN   
    37                     NaN                         NaN   
    38                     NaN                         NaN   
    39                     NaN                         NaN   
    40                     NaN                         NaN   
    41                     NaN                         NaN   
    42                     NaN                         NaN   
    43                     NaN                         NaN   
    44                     NaN                         NaN   
    45                     NaN                         NaN   
    46                     NaN                         NaN   
    47                     NaN                         NaN   
    48                     NaN                         NaN   
    49                     NaN                         NaN   

        renewables_electricity  renewables_energy_per_capita  \
    0                    73.23                           NaN   
    1                    77.19                           NaN   
    2                    76.53                           NaN   
    3                    76.39                           NaN   
    4                    77.95                           NaN   
    5                    79.19                           NaN   
    6                    86.26                           NaN   
    7                    90.82                           NaN   
    8                    99.61                           NaN   
    9                   104.29                           NaN   
    10                  113.22                           NaN   
    11                  134.69                           NaN   
    12                  152.37                           NaN   
    13                  166.14                           NaN   
    14                  172.44                           NaN   
    15                  166.77                           NaN   
    16                  194.63                           NaN   
    17                  236.08                           NaN   
    18                  250.90                           NaN   
    19                  235.03                           NaN   
    20                  258.50                           NaN   
    21                  298.49                           NaN   
    22                  342.80                           NaN   
    23                  332.98                           NaN   
    24                  349.94                           NaN   
    25                  369.12                           NaN   
    26                     NaN                           NaN   
    27                     NaN                           NaN   
    28                     NaN                           NaN   
    29                     NaN                           NaN   
    30                     NaN                           NaN   
    31                     NaN                           NaN   
    32                     NaN                           NaN   
    33                     NaN                           NaN   
    34                     NaN                           NaN   
    35                     NaN                           NaN   
    36                     NaN                           NaN   
    37                     NaN                           NaN   
    38                     NaN                           NaN   
    39                     NaN                           NaN   
    40                     NaN                           NaN   
    41                     NaN                           NaN   
    42                     NaN                           NaN   
    43                     NaN                           NaN   
    44                     NaN                           NaN   
    45                     NaN                           NaN   
    46                     NaN                           NaN   
    47                     NaN                           NaN   
    48                     NaN                           NaN   
    49                     NaN                           NaN   

        renewables_share_elec  renewables_share_energy  solar_cons_change_pct  \
    0                  19.334                      NaN                    NaN   
    1                  19.055                      NaN                    NaN   
    2                  17.667                      NaN                    NaN   
    3                  16.668                      NaN                    NaN   
    4                  15.696                      NaN                    NaN   
    5                  15.151                      NaN                    NaN   
    6                  15.765                      NaN                    NaN   
    7                  15.686                      NaN                    NaN   
    8                  16.493                      NaN                    NaN   
    9                  16.698                      NaN                    NaN   
    10                 16.484                      NaN                    NaN   
    11                 18.783                      NaN                    NaN   
    12                 19.621                      NaN                    NaN   
    13                 20.342                      NaN                    NaN   
    14                 19.959                      NaN                    NaN   
    15                 18.382                      NaN                    NaN   
    16                 20.079                      NaN                    NaN   
    17                 23.423                      NaN                    NaN   
    18                 23.426                      NaN                    NaN   
    19                 20.944                      NaN                    NaN   
    20                 23.212                      NaN                    NaN   
    21                 25.801                      NaN                    NaN   
    22                 28.061                      NaN                    NaN   
    23                 26.165                      NaN                    NaN   
    24                 25.881                      NaN                    NaN   
    25                 26.946                      NaN                    NaN   
    26                    NaN                      NaN                    NaN   
    27                    NaN                      NaN                    NaN   
    28                    NaN                      NaN                    NaN   
    29                    NaN                      NaN                    NaN   
    30                    NaN                      NaN                    NaN   
    31                    NaN                      NaN                    NaN   
    32                    NaN                      NaN                    NaN   
    33                    NaN                      NaN                    NaN   
    34                    NaN                      NaN                    NaN   
    35                    NaN                      NaN                    NaN   
    36                    NaN                      NaN                    NaN   
    37                    NaN                      NaN                    NaN   
    38                    NaN                      NaN                    NaN   
    39                    NaN                      NaN                    NaN   
    40                    NaN                      NaN                    NaN   
    41                    NaN                      NaN                    NaN   
    42                    NaN                      NaN                    NaN   
    43                    NaN                      NaN                    NaN   
    44                    NaN                      NaN                    NaN   
    45                    NaN                      NaN                    NaN   
    46                    NaN                      NaN                    NaN   
    47                    NaN                      NaN                    NaN   
    48                    NaN                      NaN                    NaN   
    49                    NaN                      NaN                    NaN   

        solar_cons_change_twh  solar_consumption  solar_elec_per_capita  \
    0                     NaN                NaN                    NaN   
    1                     NaN                NaN                    NaN   
    2                     NaN                NaN                    NaN   
    3                     NaN                NaN                    NaN   
    4                     NaN                NaN                    NaN   
    5                     NaN                NaN                    NaN   
    6                     NaN                NaN                    NaN   
    7                     NaN                NaN                    NaN   
    8                     NaN                NaN                    NaN   
    9                     NaN                NaN                    NaN   
    10                    NaN                NaN                    NaN   
    11                    NaN                NaN                    NaN   
    12                    NaN                NaN                    NaN   
    13                    NaN                NaN                    NaN   
    14                    NaN                NaN                    NaN   
    15                    NaN                NaN                    NaN   
    16                    NaN                NaN                    NaN   
    17                    NaN                NaN                    NaN   
    18                    NaN                NaN                    NaN   
    19                    NaN                NaN                    NaN   
    20                    NaN                NaN                    NaN   
    21                    NaN                NaN                    NaN   
    22                    NaN                NaN                    NaN   
    23                    NaN                NaN                    NaN   
    24                    NaN                NaN                    NaN   
    25                    NaN                NaN                    NaN   
    26                    NaN                NaN                    NaN   
    27                    NaN                NaN                    NaN   
    28                    NaN                NaN                    NaN   
    29                    NaN                NaN                    NaN   
    30                    NaN                NaN                    NaN   
    31                    NaN                NaN                    NaN   
    32                    NaN                NaN                    NaN   
    33                    NaN                NaN                    NaN   
    34                    NaN                NaN                    NaN   
    35                    NaN                NaN                    NaN   
    36                    NaN                NaN                    NaN   
    37                    NaN                NaN                    NaN   
    38                    NaN                NaN                    NaN   
    39                    NaN                NaN                    NaN   
    40                    NaN                NaN                    NaN   
    41                    NaN                NaN                    NaN   
    42                    NaN                NaN                    NaN   
    43                    NaN                NaN                    NaN   
    44                    NaN                NaN                    NaN   
    45                    NaN                NaN                    NaN   
    46                    NaN                NaN                    NaN   
    47                    NaN                NaN                    NaN   
    48                    NaN                NaN                    NaN   
    49                    NaN                NaN                    NaN   

        solar_electricity  solar_energy_per_capita  solar_share_elec  \
    0                0.00                      NaN             0.000   
    1                0.00                      NaN             0.000   
    2                0.00                      NaN             0.000   
    3                0.00                      NaN             0.000   
    4                0.00                      NaN             0.000   
    5                0.00                      NaN             0.000   
    6                0.04                      NaN             0.007   
    7                0.04                      NaN             0.007   
    8                0.04                      NaN             0.007   
    9                0.04                      NaN             0.006   
    10               0.07                      NaN             0.010   
    11               0.10                      NaN             0.014   
    12               0.52                      NaN             0.067   
    13               1.43                      NaN             0.175   
    14               2.21                      NaN             0.256   
    15               2.84                      NaN             0.313   
    16               5.13                      NaN             0.529   
    17               6.30                      NaN             0.625   
    18               6.78                      NaN             0.633   
    19              13.21                      NaN             1.177   
    20              20.10                      NaN             1.805   
    21              36.27                      NaN             3.135   
    22              37.40                      NaN             3.062   
    23              38.55                      NaN             3.029   
    24              41.41                      NaN             3.063   
    25              46.33                      NaN             3.382   
    26                NaN                      NaN               NaN   
    27                NaN                      NaN               NaN   
    28                NaN                      NaN               NaN   
    29                NaN                      NaN               NaN   
    30                NaN                      NaN               NaN   
    31                NaN                      NaN               NaN   
    32                NaN                      NaN               NaN   
    33                NaN                      NaN               NaN   
    34                NaN                      NaN               NaN   
    35                NaN                      NaN               NaN   
    36                NaN                      NaN               NaN   
    37                NaN                      NaN               NaN   
    38                NaN                      NaN               NaN   
    39                NaN                      NaN               NaN   
    40                NaN                      NaN               NaN   
    41                NaN                      NaN               NaN   
    42                NaN                      NaN               NaN   
    43                NaN                      NaN               NaN   
    44                NaN                      NaN               NaN   
    45                NaN                      NaN               NaN   
    46                NaN                      NaN               NaN   
    47                NaN                      NaN               NaN   
    48                NaN                      NaN               NaN   
    49                NaN                      NaN               NaN   

        solar_share_energy  wind_cons_change_pct  wind_cons_change_twh  \
    0                  NaN                   NaN                   NaN   
    1                  NaN                   NaN                   NaN   
    2                  NaN                   NaN                   NaN   
    3                  NaN                   NaN                   NaN   
    4                  NaN                   NaN                   NaN   
    5                  NaN                   NaN                   NaN   
    6                  NaN                   NaN                   NaN   
    7                  NaN                   NaN                   NaN   
    8                  NaN                   NaN                   NaN   
    9                  NaN                   NaN                   NaN   
    10                 NaN                   NaN                   NaN   
    11                 NaN                   NaN                   NaN   
    12                 NaN                   NaN                   NaN   
    13                 NaN                   NaN                   NaN   
    14                 NaN                   NaN                   NaN   
    15                 NaN                   NaN                   NaN   
    16                 NaN                   NaN                   NaN   
    17                 NaN                   NaN                   NaN   
    18                 NaN                   NaN                   NaN   
    19                 NaN                   NaN                   NaN   
    20                 NaN                   NaN                   NaN   
    21                 NaN                   NaN                   NaN   
    22                 NaN                   NaN                   NaN   
    23                 NaN                   NaN                   NaN   
    24                 NaN                   NaN                   NaN   
    25                 NaN                   NaN                   NaN   
    26                 NaN                   NaN                   NaN   
    27                 NaN                   NaN                   NaN   
    28                 NaN                   NaN                   NaN   
    29                 NaN                   NaN                   NaN   
    30                 NaN                   NaN                   NaN   
    31                 NaN                   NaN                   NaN   
    32                 NaN                   NaN                   NaN   
    33                 NaN                   NaN                   NaN   
    34                 NaN                   NaN                   NaN   
    35                 NaN                   NaN                   NaN   
    36                 NaN                   NaN                   NaN   
    37                 NaN                   NaN                   NaN   
    38                 NaN                   NaN                   NaN   
    39                 NaN                   NaN                   NaN   
    40                 NaN                   NaN                   NaN   
    41                 NaN                   NaN                   NaN   
    42                 NaN                   NaN                   NaN   
    43                 NaN                   NaN                   NaN   
    44                 NaN                   NaN                   NaN   
    45                 NaN                   NaN                   NaN   
    46                 NaN                   NaN                   NaN   
    47                 NaN                   NaN                   NaN   
    48                 NaN                   NaN                   NaN   
    49                 NaN                   NaN                   NaN   

        wind_consumption  wind_elec_per_capita  wind_electricity  \
    0                NaN                   NaN              0.00   
    1                NaN                   NaN              0.00   
    2                NaN                   NaN              0.00   
    3                NaN                   NaN              0.00   
    4                NaN                   NaN              0.00   
    5                NaN                   NaN              0.02   
    6                NaN                   NaN              0.05   
    7                NaN                   NaN              0.06   
    8                NaN                   NaN              0.06   
    9                NaN                   NaN              0.07   
    10               NaN                   NaN              0.10   
    11               NaN                   NaN              0.13   
    12               NaN                   NaN              0.14   
    13               NaN                   NaN              0.49   
    14               NaN                   NaN              0.62   
    15               NaN                   NaN              1.20   
    16               NaN                   NaN              1.57   
    17               NaN                   NaN              2.55   
    18               NaN                   NaN              3.47   
    19               NaN                   NaN              5.91   
    20               NaN                   NaN              5.70   
    21               NaN                   NaN              8.59   
    22               NaN                   NaN             13.50   
    23               NaN                   NaN             17.16   
    24               NaN                   NaN             18.10   
    25               NaN                   NaN             19.73   
    26               NaN                   NaN               NaN   
    27               NaN                   NaN               NaN   
    28               NaN                   NaN               NaN   
    29               NaN                   NaN               NaN   
    30               NaN                   NaN               NaN   
    31               NaN                   NaN               NaN   
    32               NaN                   NaN               NaN   
    33               NaN                   NaN               NaN   
    34               NaN                   NaN               NaN   
    35               NaN                   NaN               NaN   
    36               NaN                   NaN               NaN   
    37               NaN                   NaN               NaN   
    38               NaN                   NaN               NaN   
    39               NaN                   NaN               NaN   
    40               NaN                   NaN               NaN   
    41               NaN                   NaN               NaN   
    42               NaN                   NaN               NaN   
    43               NaN                   NaN               NaN   
    44               NaN                   NaN               NaN   
    45               NaN                   NaN               NaN   
    46               NaN                   NaN               NaN   
    47               NaN                   NaN               NaN   
    48               NaN                   NaN               NaN   
    49               NaN                   NaN               NaN   

        wind_energy_per_capita  wind_share_elec  wind_share_energy  
    0                      NaN            0.000                NaN  
    1                      NaN            0.000                NaN  
    2                      NaN            0.000                NaN  
    3                      NaN            0.000                NaN  
    4                      NaN            0.000                NaN  
    5                      NaN            0.004                NaN  
    6                      NaN            0.009                NaN  
    7                      NaN            0.010                NaN  
    8                      NaN            0.010                NaN  
    9                      NaN            0.011                NaN  
    10                     NaN            0.015                NaN  
    11                     NaN            0.018                NaN  
    12                     NaN            0.018                NaN  
    13                     NaN            0.060                NaN  
    14                     NaN            0.072                NaN  
    15                     NaN            0.132                NaN  
    16                     NaN            0.162                NaN  
    17                     NaN            0.253                NaN  
    18                     NaN            0.324                NaN  
    19                     NaN            0.527                NaN  
    20                     NaN            0.512                NaN  
    21                     NaN            0.743                NaN  
    22                     NaN            1.105                NaN  
    23                     NaN            1.348                NaN  
    24                     NaN            1.339                NaN  
    25                     NaN            1.440                NaN  
    26                     NaN              NaN                NaN  
    27                     NaN              NaN                NaN  
    28                     NaN              NaN                NaN  
    29                     NaN              NaN                NaN  
    30                     NaN              NaN                NaN  
    31                     NaN              NaN                NaN  
    32                     NaN              NaN                NaN  
    33                     NaN              NaN                NaN  
    34                     NaN              NaN                NaN  
    35                     NaN              NaN                NaN  
    36                     NaN              NaN                NaN  
    37                     NaN              NaN                NaN  
    38                     NaN              NaN                NaN  
    39                     NaN              NaN                NaN  
    40                     NaN              NaN                NaN  
    41                     NaN              NaN                NaN  
    42                     NaN              NaN                NaN  
    43                     NaN              NaN                NaN  
    44                     NaN              NaN                NaN  
    45                     NaN              NaN                NaN  
    46                     NaN              NaN                NaN  
    47                     NaN              NaN                NaN  
    48                     NaN              NaN                NaN  
    49                     NaN              NaN                NaN  
    (23377, 130)

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | year | population | gdp | biofuel_cons_change_pct | biofuel_cons_change_twh | biofuel_cons_per_capita | biofuel_consumption | biofuel_elec_per_capita | biofuel_electricity | biofuel_share_elec | biofuel_share_energy | carbon_intensity_elec | coal_cons_change_pct | coal_cons_change_twh | coal_cons_per_capita | coal_consumption | coal_elec_per_capita | coal_electricity | coal_prod_change_pct | coal_prod_change_twh | coal_prod_per_capita | coal_production | coal_share_elec | coal_share_energy | electricity_demand | electricity_demand_per_capita | electricity_generation | electricity_share_energy | energy_cons_change_pct | energy_cons_change_twh | energy_per_capita | energy_per_gdp | fossil_cons_change_pct | fossil_cons_change_twh | fossil_elec_per_capita | fossil_electricity | fossil_energy_per_capita | fossil_fuel_consumption | fossil_share_elec | fossil_share_energy | gas_cons_change_pct | gas_cons_change_twh | gas_consumption | gas_elec_per_capita | gas_electricity | gas_energy_per_capita | gas_prod_change_pct | gas_prod_change_twh | gas_prod_per_capita | gas_production | gas_share_elec | gas_share_energy | greenhouse_gas_emissions | hydro_cons_change_pct | hydro_cons_change_twh | hydro_consumption | hydro_elec_per_capita | hydro_electricity | hydro_energy_per_capita | hydro_share_elec | hydro_share_energy | low_carbon_cons_change_pct | low_carbon_cons_change_twh | low_carbon_consumption | low_carbon_elec_per_capita | low_carbon_electricity | low_carbon_energy_per_capita | low_carbon_share_elec | low_carbon_share_energy | net_elec_imports | net_elec_imports_share_demand | nuclear_cons_change_pct | nuclear_cons_change_twh | nuclear_consumption | nuclear_elec_per_capita | nuclear_electricity | nuclear_energy_per_capita | nuclear_share_elec | nuclear_share_energy | oil_cons_change_pct | oil_cons_change_twh | oil_consumption | oil_elec_per_capita | oil_electricity | oil_energy_per_capita | oil_prod_change_pct | oil_prod_change_twh | oil_prod_per_capita | oil_production | oil_share_elec | oil_share_energy | other_renewable_consumption | other_renewable_electricity | other_renewable_exc_biofuel_electricity | other_renewables_cons_change_pct | other_renewables_cons_change_twh | other_renewables_elec_per_capita | other_renewables_elec_per_capita_exc_biofuel | other_renewables_energy_per_capita | other_renewables_share_elec | other_renewables_share_elec_exc_biofuel | other_renewables_share_energy | per_capita_electricity | primary_energy_consumption | renewables_cons_change_pct | renewables_cons_change_twh | renewables_consumption | renewables_elec_per_capita | renewables_electricity | renewables_energy_per_capita | renewables_share_elec | renewables_share_energy | solar_cons_change_pct | solar_cons_change_twh | solar_consumption | solar_elec_per_capita | solar_electricity | solar_energy_per_capita | solar_share_elec | solar_share_energy | wind_cons_change_pct | wind_cons_change_twh | wind_consumption | wind_elec_per_capita | wind_electricity | wind_energy_per_capita | wind_share_elec | wind_share_energy |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| count | 23377.000000 | 1.889400e+04 | 1.178000e+04 | 2070.000000 | 7903.000000 | 6338.000000 | 8057.000000 | 6015.000000 | 6337.000000 | 6311.000000 | 6379.000000 | 6332.000000 | 5827.000000 | 6293.000000 | 5145.000000 | 6405.000000 | 6486.000000 | 7168.000000 | 9922.000000 | 16562.000000 | 14808.000000 | 16822.000000 | 7142.000000 | 6379.000000 | 6378.000000 | 6056.000000 | 7913.000000 | 4103.000000 | 12745.000000 | 12978.000000 | 11086.000000 | 7882.000000 | 6267.000000 | 6293.000000 | 6526.000000 | 7208.000000 | 5145.000000 | 6405.000000 | 7182.000000 | 6379.000000 | 5643.000000 | 6293.000000 | 6405.000000 | 6343.000000 | 7025.000000 | 5145.000000 | 8.103000e+03 | 16990.000000 | 15028.000000 | 17251.000000 | 6999.000000 | 6379.000000 | 6028.000000 | 5686.000000 | 6293.000000 | 6405.000000 | 8501.000000 | 9603.000000 | 5145.000000 | 7777.000000 | 6379.000000 | 5902.000000 | 6293.000000 | 6405.000000 | 8596.000000 | 9698.000000 | 5145.000000 | 7872.000000 | 6379.000000 | 6056.000000 | 6032.000000 | 2579.000000 | 7717.000000 | 7859.000000 | 9090.00000 | 10192.000000 | 6585.000000 | 7718.000000 | 6379.000000 | 6267.000000 | 6293.000000 | 6405.000000 | 6465.000000 | 7147.000000 | 5145.000000 | 10182.000000 | 17729.000000 | 1.557400e+04 | 17992.000000 | 7121.000000 | 6379.000000 | 6405.000000 | 9670.000000 | 5716.000000 | 3988.000000 | 6293.000000 | 8568.000000 | 5394.000000 | 5145.000000 | 7844.000000 | 5690.000000 | 6379.000000 | 7071.000000 | 13255.000000 | 5895.000000 | 6293.000000 | 6405.000000 | 8596.000000 | 9698.000000 | 5145.000000 | 7872.000000 | 6379.000000 | 2515.000000 | 6293.000000 | 6405.000000 | 8613.000000 | 9715.000000 | 5145.000000 | 7869.000000 | 6379.000000 | 2798.000000 | 6293.000000 | 6405.000000 | 8405.000000 | 9507.000000 | 5145.000000 | 7661.000000 | 6379.000000 |
| mean | 1976.238611 | 1.058587e+08 | 4.257565e+11 | 43.478804 | 1.054261 | 55.157113 | 15.092054 | 70.470840 | 12.503951 | 1.961657 | 0.227463 | 477.173915 | 22.886058 | 27.702004 | 5805.017581 | 1682.740230 | 697.873281 | 329.176026 | 18.372174 | 17.013823 | 3468.445644 | 988.387708 | 17.096441 | 18.215400 | 647.694695 | 4047.756597 | 803.999004 | 16.126472 | 4.237759 | 83.495941 | 25909.065818 | 1.686102 | 3.278364 | 96.807090 | 2457.120613 | 550.165560 | 31749.414911 | 5271.007780 | 64.951548 | 86.070841 | 18.526292 | 33.585067 | 1284.206380 | 925.271587 | 185.481524 | 9977.035027 | 1.150588e+14 | 17.562447 | 6655.444323 | 625.121302 | 19.838566 | 20.096153 | 339.994720 | 5.826474 | 7.817135 | 379.975274 | 978.136167 | 121.586482 | 3449.316153 | 25.093301 | 9.337810 | 11.394551 | 29.272078 | 793.534450 | 1502.892359 | 262.000846 | 5723.048325 | 35.613497 | 13.929158 | 0.100134 | 1.187137 | 32.428606 | 5.482233 | 228.029940 | 311.94326 | 91.700227 | 1123.541072 | 5.742481 | 2.811101 | 3.079877 | 35.520018 | 2304.061160 | 891.481454 | 44.480054 | 15967.362331 | 21.800835 | 23.929228 | 2.597502e+04 | 1230.348421 | 29.113978 | 47.759285 | 42.552749 | 13.458440 | 2.122699 | 32.761337 | 2.369019 | 104.393623 | 71.054785 | 470.588334 | 2.422036 | 0.767517 | 0.814829 | 4038.548475 | 4254.768667 | 11.091356 | 22.549306 | 513.739404 | 1173.032590 | 165.644745 | 4285.046777 | 29.985851 | 11.118054 | 124.399043 | 5.017571 | 23.625814 | 32.996921 | 10.836904 | 82.236837 | 1.115394 | 0.219802 | 290.408294 | 6.021235 | 48.691257 | 70.093757 | 21.368873 | 214.958760 | 1.712025 | 0.518141 |
| std | 35.331092 | 4.720948e+08 | 3.507870e+12 | 286.672317 | 6.641947 | 180.660550 | 75.942529 | 200.084735 | 53.260917 | 5.353900 | 0.662848 | 241.445514 | 762.940352 | 222.550671 | 8403.058270 | 5153.876458 | 1336.220403 | 1164.958411 | 615.977898 | 198.647187 | 9727.471340 | 3586.851616 | 24.001961 | 19.035018 | 2579.025996 | 5085.240922 | 2687.184830 | 7.109147 | 46.829466 | 497.365883 | 38288.434929 | 1.637284 | 22.531171 | 498.967728 | 3166.453426 | 1807.932226 | 33139.266335 | 14359.423359 | 31.113919 | 14.523628 | 308.302489 | 148.805514 | 3670.941632 | 2322.092367 | 596.454542 | 21604.974400 | 1.035721e+16 | 110.810221 | 37523.187921 | 2484.993625 | 26.575271 | 18.935074 | 1384.212975 | 38.273605 | 46.671638 | 1033.366729 | 3186.970650 | 380.280838 | 10375.112749 | 29.316617 | 12.138771 | 112.517534 | 116.692881 | 2374.575375 | 3955.641663 | 896.772765 | 13271.243644 | 31.500370 | 14.523628 | 8.912345 | 41.023108 | 328.384623 | 43.785321 | 852.477995 | 957.54868 | 344.330365 | 2928.630144 | 12.980328 | 5.979653 | 22.063270 | 233.888770 | 6079.290687 | 1920.409276 | 140.062008 | 16898.619153 | 441.906420 | 213.130043 | 1.640531e+05 | 4243.655989 | 36.294164 | 20.054104 | 159.859833 | 54.228704 | 7.661298 | 516.287115 | 10.578808 | 731.839648 | 893.639188 | 2963.942651 | 6.119125 | 3.748828 | 2.173076 | 5042.936483 | 14897.508937 | 113.451949 | 101.024860 | 1572.129560 | 3693.708702 | 590.606167 | 12497.247654 | 30.603043 | 13.269041 | 704.897749 | 38.692250 | 179.415252 | 126.889712 | 87.116768 | 302.862169 | 3.337849 | 0.766125 | 6070.498582 | 34.260028 | 281.755752 | 277.601213 | 127.539440 | 733.879405 | 4.962741 | 1.722172 |
| min | 1900.000000 | 1.776000e+03 | 1.642060e+08 | -100.000000 | -59.084000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -1988.192000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -2376.152000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 1.040000 | -100.000000 | -12613.266000 | 0.000000 | 0.000000 | -49.591000 | -9069.922000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 13.874000 | -95.245000 | -3749.125000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -1.000000e+02 | -4092.556000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -81.250000 | -441.637000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -88.208000 | -669.799000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -93.320000 | -772.594000 | -100.000000 | -534.551000 | 0.000000 | 0.00000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -73.921000 | -4896.020000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -6455.246000 | 0.000000e+00 | 0.000000 | 0.000000 | 8.058000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -48.202000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -92.641000 | -430.247000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -4.592000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -100.000000 | -46.535000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| 25% | 1949.000000 | 1.599088e+06 | 1.426394e+10 | -0.968000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 297.785000 | -4.980000 | -1.297000 | 304.310000 | 4.349000 | 0.000000 | 0.000000 | -4.082250 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 2.001000 | 1.540000 | 661.867000 | 2.250000 | 12.261000 | -0.525000 | -0.052000 | 2833.457000 | 0.769000 | -0.668500 | -1.397000 | 249.382250 | 0.610000 | 10360.155000 | 142.380000 | 42.831250 | 80.819000 | -0.557000 | 0.000000 | 11.881000 | 0.000000 | 0.000000 | 613.122000 | -8.640000e-01 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 4.941500 | 0.300000 | -3.890250 | -0.519000 | 3.517000 | 6.543000 | 0.100000 | 121.071000 | 0.595000 | 1.104500 | -0.604250 | -0.028000 | 7.050000 | 31.639250 | 0.245000 | 259.640000 | 5.744750 | 3.336000 | 0.000000 | 0.000000 | -1.425000 | 0.000000 | 0.000000 | 0.00000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | -1.194500 | -1.666000 | 80.389000 | 26.570000 | 0.150000 | 5097.861000 | -3.091750 | 0.000000 | 0.000000e+00 | 0.000000 | 2.010000 | 33.958000 | 0.000000 | 0.000000 | 0.000000 | -0.270750 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 654.084000 | 8.002500 | -1.338000 | -0.061000 | 5.299000 | 29.330250 | 0.220000 | 208.402000 | 3.704000 | 2.127000 | 10.564000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 2.329000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| 50% | 1985.000000 | 6.951653e+06 | 4.357680e+10 | 6.695500 | 0.000000 | 0.000000 | 0.000000 | 0.876000 | 0.020000 | 0.153000 | 0.000000 | 523.810000 | 1.269000 | 0.023000 | 2581.504000 | 47.364000 | 0.000000 | 0.270000 | 2.222500 | 0.000000 | 30.580000 | 1.625500 | 1.713000 | 12.559000 | 12.460000 | 2578.041500 | 21.860000 | 15.473000 | 2.483000 | 0.802000 | 12666.641500 | 1.250500 | 2.623000 | 7.005000 | 1407.191000 | 9.595000 | 24974.670000 | 406.549000 | 70.911000 | 90.365000 | 4.083000 | 1.872000 | 82.809000 | 90.290000 | 2.540000 | 4265.978000 | 4.167000e+00 | 0.000000 | 0.000000 | 0.000000 | 9.962000 | 16.468000 | 3.330000 | 2.818500 | 0.128000 | 28.391000 | 138.457000 | 3.618000 | 627.570000 | 13.631000 | 5.361000 | 4.364000 | 1.014000 | 51.767000 | 262.954500 | 6.150000 | 1480.613000 | 29.614500 | 9.635000 | 0.000000 | 0.000000 | 3.320000 | 0.000000 | 0.000000 | 0.00000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 2.386000 | 3.615000 | 204.001000 | 155.494000 | 1.240000 | 11817.343000 | 1.756000 | 0.000000 | 5.566500e+00 | 1.896000 | 8.645000 | 43.903000 | 0.555000 | 0.030000 | 0.000000 | 5.055000 | 0.000000 | 0.239000 | 0.000000 | 19.933000 | 0.260000 | 0.000000 | 0.118000 | 2567.543000 | 91.187000 | 4.529000 | 0.701000 | 37.118000 | 219.620500 | 4.536000 | 914.872000 | 18.614500 | 6.551000 | 28.408000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 18.349500 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| 75% | 2005.000000 | 2.581793e+07 | 1.830576e+11 | 23.320750 | 0.000000 | 0.506750 | 0.062000 | 44.131000 | 0.880000 | 1.600500 | 0.049500 | 650.000000 | 7.309500 | 6.111000 | 8447.372000 | 446.305000 | 802.323250 | 35.634500 | 9.101500 | 0.887000 | 2090.021000 | 122.957500 | 31.754000 | 29.608000 | 93.567500 | 5738.090500 | 156.591000 | 18.611000 | 6.301000 | 16.594000 | 36635.574250 | 2.065750 | 5.971000 | 41.473000 | 3521.203750 | 123.237500 | 40051.789000 | 1870.448000 | 94.197750 | 96.664000 | 9.988500 | 16.274000 | 440.570000 | 869.078500 | 47.000000 | 10490.071000 | 1.099150e+01 | 1.348250 | 770.654500 | 62.224500 | 27.876500 | 28.062500 | 40.685000 | 10.733750 | 4.757000 | 157.449000 | 705.427000 | 30.505000 | 2269.737000 | 41.828000 | 11.988500 | 11.180750 | 10.937000 | 263.190000 | 1414.662500 | 48.857500 | 5511.771000 | 59.333000 | 19.181000 | 0.510000 | 2.181750 | 14.155000 | 0.000000 | 25.768000 | 0.00000 | 3.982500 | 150.660000 | 2.192250 | 2.137000 | 6.423000 | 20.542000 | 1013.222000 | 573.940000 | 12.415000 | 21160.748000 | 10.198000 | 1.756000 | 2.450072e+03 | 185.721750 | 50.498000 | 60.314500 | 11.225000 | 1.643000 | 0.000000 | 13.760750 | 0.441000 | 39.709500 | 0.000000 | 224.509000 | 1.850250 | 0.000000 | 0.706000 | 5745.675000 | 772.244500 | 12.001000 | 7.878000 | 190.562000 | 926.573000 | 36.343250 | 3235.735000 | 50.000000 | 15.007500 | 64.152000 | 0.014000 | 0.094000 | 0.885000 | 0.030000 | 2.442000 | 0.294000 | 0.006000 | 45.210750 | 0.096000 | 0.916000 | 2.196000 | 0.134000 | 25.914000 | 0.630000 | 0.074500 |
| max | 2025.000000 | 8.231613e+09 | 1.301126e+14 | 6373.062000 | 144.290000 | 2587.708000 | 1366.878000 | 2450.791000 | 710.410000 | 77.586000 | 7.582000 | 1306.720000 | 55400.000000 | 2811.242000 | 96194.445000 | 45850.543000 | 9421.678000 | 10538.940000 | 44965.750000 | 3189.062000 | 162212.781000 | 50618.328000 | 100.000000 | 89.157000 | 31772.350000 | 56048.727000 | 31772.350000 | 68.996000 | 4462.329000 | 10790.422000 | 651836.562000 | 25.253000 | 1553.105000 | 9430.391000 | 23813.863000 | 18275.510000 | 318559.688000 | 142420.891000 | 100.000000 | 100.000000 | 15299.998000 | 3625.422000 | 41278.270000 | 23813.863000 | 6921.140000 | 288358.531000 | 9.323217e+17 | 4146.363000 | 852312.125000 | 41244.516000 | 100.000000 | 91.942000 | 14570.480000 | 1750.000000 | 485.917000 | 10860.753000 | 40911.043000 | 4434.970000 | 105413.984000 | 100.000000 | 71.417000 | 7518.204000 | 2359.283000 | 32850.859000 | 56048.727000 | 13538.060000 | 153153.984000 | 100.000000 | 86.126000 | 66.670000 | 100.000000 | 11200.001000 | 875.458000 | 7494.948000 | 8908.02000 | 2811.570000 | 24744.818000 | 88.011000 | 41.661000 | 1553.105000 | 2993.727000 | 55292.082000 | 14645.941000 | 1366.094000 | 156814.859000 | 26472.602000 | 5856.434000 | 3.443292e+06 | 52831.051000 | 100.000000 | 100.000000 | 2476.357000 | 799.740000 | 89.330000 | 21131.334000 | 165.264000 | 17032.252000 | 17032.252000 | 53224.312000 | 77.586000 | 48.450000 | 31.244000 | 56048.727000 | 176737.094000 | 7518.204000 | 2164.578000 | 25979.023000 | 56048.727000 | 10726.490000 | 153153.984000 | 100.000000 | 86.126000 | 21800.000000 | 1123.988000 | 5150.569000 | 2079.408000 | 2778.640000 | 4584.596000 | 50.000000 | 9.881000 | 242384.859000 | 642.617000 | 6124.465000 | 4015.416000 | 2713.140000 | 9315.287000 | 58.214000 | 26.085000 |

</div>

## Clean the Data

``` python
owid_data.shape

owid_data['iso_code'].isna().head(100)

owid_data = owid_data[(owid_data["iso_code"].notna()) & (owid_data["gdp"].notna())]

owid_data['gdp'].describe()

### This makes the gdp column more readable 
owid_data["gdp_billions"] = owid_data["gdp"]/1000000000

owid_data["gdp_billions"].describe()

owid_data.columns

### I want to group the individual countries to see if their growth is correlated to specific energy use

owid_data["country"].dtype
owid_data["year"].dtype

sorted_owid = owid_data.sort_values(["country", "year"]).groupby("country")

owid_data = owid_data.sort_values(["country", "year"])

owid_data["gdp_growth"] = sorted_owid["gdp"].pct_change()

sorted_owid.head(2)
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | country | year | iso_code | population | gdp | biofuel_cons_change_pct | biofuel_cons_change_twh | biofuel_cons_per_capita | biofuel_consumption | biofuel_elec_per_capita | biofuel_electricity | biofuel_share_elec | biofuel_share_energy | carbon_intensity_elec | coal_cons_change_pct | coal_cons_change_twh | coal_cons_per_capita | coal_consumption | coal_elec_per_capita | coal_electricity | coal_prod_change_pct | coal_prod_change_twh | coal_prod_per_capita | coal_production | coal_share_elec | coal_share_energy | electricity_demand | electricity_demand_per_capita | electricity_generation | electricity_share_energy | energy_cons_change_pct | energy_cons_change_twh | energy_per_capita | energy_per_gdp | fossil_cons_change_pct | fossil_cons_change_twh | fossil_elec_per_capita | fossil_electricity | fossil_energy_per_capita | fossil_fuel_consumption | fossil_share_elec | fossil_share_energy | gas_cons_change_pct | gas_cons_change_twh | gas_consumption | gas_elec_per_capita | gas_electricity | gas_energy_per_capita | gas_prod_change_pct | gas_prod_change_twh | gas_prod_per_capita | gas_production | gas_share_elec | gas_share_energy | greenhouse_gas_emissions | hydro_cons_change_pct | hydro_cons_change_twh | hydro_consumption | hydro_elec_per_capita | hydro_electricity | hydro_energy_per_capita | hydro_share_elec | hydro_share_energy | low_carbon_cons_change_pct | low_carbon_cons_change_twh | low_carbon_consumption | low_carbon_elec_per_capita | low_carbon_electricity | low_carbon_energy_per_capita | low_carbon_share_elec | low_carbon_share_energy | net_elec_imports | net_elec_imports_share_demand | nuclear_cons_change_pct | nuclear_cons_change_twh | nuclear_consumption | nuclear_elec_per_capita | nuclear_electricity | nuclear_energy_per_capita | nuclear_share_elec | nuclear_share_energy | oil_cons_change_pct | oil_cons_change_twh | oil_consumption | oil_elec_per_capita | oil_electricity | oil_energy_per_capita | oil_prod_change_pct | oil_prod_change_twh | oil_prod_per_capita | oil_production | oil_share_elec | oil_share_energy | other_renewable_consumption | other_renewable_electricity | other_renewable_exc_biofuel_electricity | other_renewables_cons_change_pct | other_renewables_cons_change_twh | other_renewables_elec_per_capita | other_renewables_elec_per_capita_exc_biofuel | other_renewables_energy_per_capita | other_renewables_share_elec | other_renewables_share_elec_exc_biofuel | other_renewables_share_energy | per_capita_electricity | primary_energy_consumption | renewables_cons_change_pct | renewables_cons_change_twh | renewables_consumption | renewables_elec_per_capita | renewables_electricity | renewables_energy_per_capita | renewables_share_elec | renewables_share_energy | solar_cons_change_pct | solar_cons_change_twh | solar_consumption | solar_elec_per_capita | solar_electricity | solar_energy_per_capita | solar_share_elec | solar_share_energy | wind_cons_change_pct | wind_cons_change_twh | wind_consumption | wind_elec_per_capita | wind_electricity | wind_energy_per_capita | wind_share_elec | wind_share_energy | gdp_billions |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 76 | Afghanistan | 1950 | AFG | 7776180.0 | 9.421400e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 180.000 | 0.073 | 14.657 | 0.114 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 9.421400 |
| 77 | Afghanistan | 1951 | AFG | 7879343.0 | 9.692280e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 7.143 | 0.008 | 15.498 | 0.122 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 9.692280 |
| 523 | Albania | 1900 | ALB | 805974.0 | 8.736000e+08 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.873600 |
| 533 | Albania | 1910 | ALB | 881057.0 | 1.086382e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 1.086382 |
| 661 | Algeria | 1913 | DZA | 5620343.0 | 1.019144e+10 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 10.191438 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 22991 | Yemen | 1981 | YEM | 9882368.0 | 3.537265e+10 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | 1.943 | 0.544 | 2886.937 | 0.807 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.0 | 0.0 | 0.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 28.53 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 35.372649 |
| 23177 | Zambia | 1950 | ZMB | 2321310.0 | 2.690862e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 2.690862 |
| 23178 | Zambia | 1951 | ZMB | 2393306.0 | 2.864267e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0.000 | 0.000 | 0.000 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 2.864267 |
| 23302 | Zimbabwe | 1950 | ZWE | 2790908.0 | 3.186970e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 10.949 | 1.710 | 6207.316 | 17.324 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 3.186970 |
| 23303 | Zimbabwe | 1951 | ZWE | 2880901.0 | 3.396533e+09 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 8.083 | 1.400 | 6499.460 | 18.724 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 3.396533 |

<p>330 rows × 131 columns</p>
</div>

I want to remove any observations where the country code is blank and
where GDP is blank. Per the codebook those represent other organizations
or sometimes continents. I also removed any rows that do not have a gdp
value because I want to see how energy use changes a country’s GDP. I
will have to make a copy of this file once I narrow down the scope of
the project, but cleaning up that part of the data was my first
objective. I also created a category to see how GDP growth changed in a
percentage. That column is interesting to me because there are 31 years
for the countries in the project.

### Remove any columns that are extra in the dataset or that I wont be using

## Is this possible to do all at once?

``` python
### I want to create a smaller window so that we have more informaiton for teh enenrgy usage. 90-20 has less NA values to pick from.
data_window = owid_data[(owid_data["year"] >= 1990) & (owid_data["year"] <= 2020)]

data_window['energy_per_gdp']

data_window = data_window.fillna(0)

data_window = data_window.drop(columns=data_window.filter(like="change_pct").columns)

data_window = data_window.drop(columns=owid_data.filter(like="energy_per_capita").columns)

data_window = data_window.drop(columns=owid_data.filter(like="cons_per_capita").columns)

data_window = data_window.drop(columns=owid_data.filter(like="elec_per_capita").columns)

data_window = data_window.drop(columns=owid_data.filter(like="share").columns)

data_window = data_window.drop(columns=owid_data.filter(like = "_change_twh"))

data_window.head(30)
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | country | year | iso_code | population | gdp | biofuel_consumption | biofuel_electricity | carbon_intensity_elec | coal_consumption | coal_electricity | coal_prod_per_capita | coal_production | electricity_demand | electricity_demand_per_capita | electricity_generation | energy_per_gdp | fossil_electricity | fossil_fuel_consumption | gas_consumption | gas_electricity | gas_prod_per_capita | gas_production | greenhouse_gas_emissions | hydro_consumption | hydro_electricity | low_carbon_consumption | low_carbon_electricity | net_elec_imports | nuclear_consumption | nuclear_electricity | oil_consumption | oil_electricity | oil_prod_per_capita | oil_production | other_renewable_consumption | other_renewable_electricity | other_renewable_exc_biofuel_electricity | per_capita_electricity | primary_energy_consumption | renewables_consumption | renewables_electricity | solar_consumption | solar_electricity | wind_consumption | wind_electricity | gdp_billions | gdp_growth |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 116 | Afghanistan | 1990 | AFG | 12045664.0 | 1.306598e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 50.607 | 0.610 | 0.00 | 0.000 | 0.00 | 2.311 | 0.00 | 0.0 | 0.0 | 0.0 | 2651.658 | 31.941 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 30.197 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 13.065984 | -0.031396 |
| 117 | Afghanistan | 1991 | AFG | 12238879.0 | 1.204736e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 44.590 | 0.546 | 0.00 | 0.000 | 0.00 | 1.037 | 0.00 | 0.0 | 0.0 | 0.0 | 276.030 | 3.378 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 12.497 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 12.047362 | -0.077960 |
| 118 | Afghanistan | 1992 | AFG | 13278983.0 | 1.267754e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 3.498 | 0.046 | 0.00 | 0.000 | 0.00 | 0.647 | 0.00 | 0.0 | 0.0 | 0.0 | 245.031 | 3.254 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 8.207 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 12.677540 | 0.052308 |
| 119 | Afghanistan | 1993 | AFG | 14943175.0 | 9.834582e+09 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 2.720 | 0.041 | 0.00 | 0.000 | 0.00 | 0.829 | 0.00 | 0.0 | 0.0 | 0.0 | 217.742 | 3.254 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 8.155 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 9.834582 | -0.224252 |
| 120 | Afghanistan | 1994 | AFG | 16250800.0 | 7.919856e+09 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 2.144 | 0.035 | 0.00 | 0.000 | 0.00 | 0.994 | 0.00 | 0.0 | 0.0 | 0.0 | 200.136 | 3.252 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 7.871 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 7.919856 | -0.194693 |
| 121 | Afghanistan | 1995 | AFG | 17065837.0 | 1.230753e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 1.702 | 0.029 | 0.00 | 0.000 | 0.00 | 0.536 | 0.00 | 0.0 | 0.0 | 0.0 | 127.052 | 2.168 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 6.596 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 12.307525 | 0.554009 |
| 122 | Afghanistan | 1996 | AFG | 17763266.0 | 1.207013e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 0.981 | 0.017 | 0.00 | 0.000 | 0.00 | 0.543 | 0.00 | 0.0 | 0.0 | 0.0 | 140.433 | 2.495 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 6.553 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 12.070125 | -0.019289 |
| 123 | Afghanistan | 1997 | AFG | 18452100.0 | 1.185075e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 0.630 | 0.012 | 0.00 | 0.000 | 0.00 | 0.531 | 0.00 | 0.0 | 0.0 | 0.0 | 135.190 | 2.495 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 6.296 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 11.850753 | -0.018175 |
| 124 | Afghanistan | 1998 | AFG | 19159996.0 | 1.169217e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 0.606 | 0.012 | 0.00 | 0.000 | 0.00 | 0.526 | 0.00 | 0.0 | 0.0 | 0.0 | 130.196 | 2.495 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 6.156 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 11.692171 | -0.013382 |
| 125 | Afghanistan | 1999 | AFG | 19887792.0 | 1.151732e+10 | 0.0 | 0.0 | 0.00 | 0.0 | 0.00 | 0.292 | 0.006 | 0.00 | 0.000 | 0.00 | 0.534 | 0.00 | 0.0 | 0.0 | 0.0 | 125.431 | 2.495 | 0.00 | 0.0 | 0.00 | 0.0 | 0.00 | 0.00 | 0.0 | 0.0 | 0.0 | 0.00 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.000 | 6.150 | 0.0 | 0.00 | 0.0 | 0.00 | 0.0 | 0.0 | 11.517316 | -0.014955 |
| 126 | Afghanistan | 2000 | AFG | 20130334.0 | 1.128379e+10 | 0.0 | 0.0 | 250.00 | 0.0 | 0.00 | 0.289 | 0.006 | 0.57 | 28.315 | 0.48 | 0.469 | 0.17 | 0.0 | 0.0 | 0.0 | 123.920 | 2.495 | 0.12 | 0.0 | 0.31 | 0.0 | 0.31 | 0.09 | 0.0 | 0.0 | 0.0 | 0.17 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 23.845 | 5.288 | 0.0 | 0.31 | 0.0 | 0.00 | 0.0 | 0.0 | 11.283794 | -0.020276 |
| 127 | Afghanistan | 2001 | AFG | 20284303.0 | 1.102127e+10 | 0.0 | 0.0 | 217.39 | 0.0 | 0.04 | 7.442 | 0.151 | 0.78 | 38.453 | 0.69 | 0.331 | 0.19 | 0.0 | 0.0 | 0.0 | 26.735 | 0.542 | 0.15 | 0.0 | 0.50 | 0.0 | 0.50 | 0.09 | 0.0 | 0.0 | 0.0 | 0.15 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 34.016 | 3.649 | 0.0 | 0.50 | 0.0 | 0.00 | 0.0 | 0.0 | 11.021273 | -0.023265 |
| 128 | Afghanistan | 2002 | AFG | 21378123.0 | 1.880487e+10 | 0.0 | 0.0 | 169.01 | 0.0 | 0.04 | 5.703 | 0.122 | 0.81 | 37.889 | 0.71 | 0.177 | 0.15 | 0.0 | 0.0 | 0.0 | 25.367 | 0.542 | 0.12 | 0.0 | 0.56 | 0.0 | 0.56 | 0.10 | 0.0 | 0.0 | 0.0 | 0.11 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 33.212 | 3.328 | 0.0 | 0.56 | 0.0 | 0.00 | 0.0 | 0.0 | 18.804872 | 0.706234 |
| 129 | Afghanistan | 2003 | AFG | 22733053.0 | 2.107434e+10 | 0.0 | 0.0 | 241.76 | 0.0 | 0.09 | 8.939 | 0.203 | 1.01 | 44.429 | 0.91 | 0.188 | 0.28 | 0.0 | 0.0 | 0.0 | 9.542 | 0.217 | 0.22 | 0.0 | 0.63 | 0.0 | 0.63 | 0.10 | 0.0 | 0.0 | 0.0 | 0.19 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 40.030 | 3.968 | 0.0 | 0.63 | 0.0 | 0.00 | 0.0 | 0.0 | 21.074343 | 0.120685 |
| 130 | Afghanistan | 2004 | AFG | 23560656.0 | 2.233257e+10 | 0.0 | 0.0 | 227.85 | 0.0 | 0.06 | 8.378 | 0.197 | 0.89 | 37.775 | 0.79 | 0.166 | 0.23 | 0.0 | 0.0 | 0.0 | 9.207 | 0.217 | 0.18 | 0.0 | 0.56 | 0.0 | 0.56 | 0.10 | 0.0 | 0.0 | 0.0 | 0.17 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 33.530 | 3.717 | 0.0 | 0.56 | 0.0 | 0.00 | 0.0 | 0.0 | 22.332571 | 0.059704 |
| 131 | Afghanistan | 2005 | AFG | 24404575.0 | 2.539769e+10 | 0.0 | 0.0 | 219.51 | 0.0 | 0.06 | 7.850 | 0.192 | 0.92 | 37.698 | 0.82 | 0.197 | 0.23 | 0.0 | 0.0 | 0.0 | 8.888 | 0.217 | 0.18 | 0.0 | 0.59 | 0.0 | 0.59 | 0.10 | 0.0 | 0.0 | 0.0 | 0.17 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 33.600 | 5.014 | 0.0 | 0.59 | 0.0 | 0.00 | 0.0 | 0.0 | 25.397687 | 0.137249 |
| 132 | Afghanistan | 2006 | AFG | 25424100.0 | 2.870440e+10 | 0.0 | 0.0 | 255.56 | 0.0 | 0.15 | 7.992 | 0.203 | 1.33 | 52.313 | 0.90 | 0.228 | 0.26 | 0.0 | 0.0 | 0.0 | 8.532 | 0.217 | 0.23 | 0.0 | 0.64 | 0.0 | 0.64 | 0.43 | 0.0 | 0.0 | 0.0 | 0.11 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.399 | 6.531 | 0.0 | 0.64 | 0.0 | 0.00 | 0.0 | 0.0 | 28.704400 | 0.130197 |
| 133 | Afghanistan | 2007 | AFG | 25909852.0 | 3.450753e+10 | 0.0 | 0.0 | 227.72 | 0.0 | 0.15 | 54.450 | 1.411 | 1.62 | 62.524 | 1.01 | 0.225 | 0.26 | 0.0 | 0.0 | 0.0 | 16.744 | 0.434 | 0.23 | 0.0 | 0.75 | 0.0 | 0.75 | 0.61 | 0.0 | 0.0 | 0.0 | 0.11 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 38.981 | 7.758 | 0.0 | 0.75 | 0.0 | 0.00 | 0.0 | 0.0 | 34.507530 | 0.202169 |
| 134 | Afghanistan | 2008 | AFG | 26482631.0 | 3.656104e+10 | 0.0 | 0.0 | 256.41 | 0.0 | 0.13 | 76.072 | 2.015 | 1.53 | 57.774 | 0.78 | 0.411 | 0.24 | 0.0 | 0.0 | 0.0 | 20.477 | 0.542 | 0.20 | 0.0 | 0.54 | 0.0 | 0.54 | 0.75 | 0.0 | 0.0 | 0.0 | 0.11 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 29.453 | 15.040 | 0.0 | 0.54 | 0.0 | 0.00 | 0.0 | 0.0 | 36.561043 | 0.059509 |
| 135 | Afghanistan | 2009 | AFG | 27466102.0 | 4.435872e+10 | 0.0 | 0.0 | 112.36 | 0.0 | 0.06 | 105.688 | 2.903 | 2.04 | 74.273 | 0.89 | 0.569 | 0.11 | 0.0 | 0.0 | 0.0 | 11.846 | 0.325 | 0.10 | 0.0 | 0.78 | 0.0 | 0.78 | 1.15 | 0.0 | 0.0 | 0.0 | 0.05 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 32.404 | 25.258 | 0.0 | 0.78 | 0.0 | 0.00 | 0.0 | 0.0 | 44.358722 | 0.213278 |
| 136 | Afghanistan | 2010 | AFG | 28284088.0 | 4.739943e+10 | 0.0 | 0.0 | 136.36 | 0.0 | 0.06 | 148.816 | 4.209 | 2.75 | 97.228 | 0.88 | 0.680 | 0.13 | 0.0 | 0.0 | 0.0 | 54.413 | 1.539 | 0.12 | 0.0 | 0.75 | 0.0 | 0.75 | 1.87 | 0.0 | 0.0 | 0.0 | 0.07 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 31.113 | 32.244 | 0.0 | 0.75 | 0.0 | 0.00 | 0.0 | 0.0 | 47.399426 | 0.068548 |
| 137 | Afghanistan | 2011 | AFG | 29347708.0 | 5.332634e+10 | 0.0 | 0.0 | 194.81 | 0.0 | 0.10 | 292.780 | 8.592 | 3.50 | 119.260 | 0.77 | 0.776 | 0.17 | 0.0 | 0.0 | 0.0 | 59.647 | 1.751 | 0.15 | 0.0 | 0.60 | 0.0 | 0.60 | 2.73 | 0.0 | 0.0 | 0.0 | 0.07 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 26.237 | 41.391 | 0.0 | 0.60 | 0.0 | 0.00 | 0.0 | 0.0 | 53.326336 | 0.125042 |
| 138 | Afghanistan | 2012 | AFG | 30560036.0 | 5.916690e+10 | 0.0 | 0.0 | 147.73 | 0.0 | 0.07 | 235.571 | 7.199 | 3.95 | 129.254 | 0.88 | 0.660 | 0.14 | 0.0 | 0.0 | 0.0 | 56.891 | 1.739 | 0.13 | 0.0 | 0.71 | 0.0 | 0.74 | 3.07 | 0.0 | 0.0 | 0.0 | 0.07 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 28.796 | 39.021 | 0.0 | 0.74 | 0.0 | 0.03 | 0.0 | 0.0 | 59.166900 | 0.109525 |
| 139 | Afghanistan | 2013 | AFG | 31622709.0 | 6.299370e+10 | 0.0 | 0.0 | 180.18 | 0.0 | 0.12 | 247.299 | 7.820 | 4.73 | 149.576 | 1.11 | 0.506 | 0.22 | 0.0 | 0.0 | 0.0 | 52.989 | 1.676 | 0.20 | 0.0 | 0.86 | 0.0 | 0.89 | 3.62 | 0.0 | 0.0 | 0.0 | 0.10 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.101 | 31.869 | 0.0 | 0.89 | 0.0 | 0.03 | 0.0 | 0.0 | 62.993700 | 0.064678 |
| 140 | Afghanistan | 2014 | AFG | 32792528.0 | 6.434611e+10 | 0.0 | 0.0 | 129.31 | 0.0 | 0.11 | 268.645 | 8.810 | 4.87 | 148.509 | 1.16 | 0.414 | 0.16 | 0.0 | 0.0 | 0.0 | 46.932 | 1.539 | 0.15 | 0.0 | 0.97 | 0.0 | 1.00 | 3.71 | 0.0 | 0.0 | 0.0 | 0.05 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.374 | 26.630 | 0.0 | 1.00 | 0.0 | 0.03 | 0.0 | 0.0 | 64.346106 | 0.021469 |
| 141 | Afghanistan | 2015 | AFG | 33831767.0 | 6.278339e+10 | 0.0 | 0.0 | 118.64 | 0.0 | 0.10 | 234.241 | 7.925 | 4.96 | 146.608 | 1.18 | 0.493 | 0.15 | 0.0 | 0.0 | 0.0 | 46.869 | 1.586 | 0.14 | 0.0 | 1.00 | 0.0 | 1.03 | 3.78 | 0.0 | 0.0 | 0.0 | 0.05 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 34.878 | 30.954 | 0.0 | 1.03 | 0.0 | 0.03 | 0.0 | 0.0 | 62.783392 | -0.024286 |
| 142 | Afghanistan | 2016 | AFG | 34700613.0 | 6.437222e+10 | 0.0 | 0.0 | 115.70 | 0.0 | 0.09 | 284.089 | 9.858 | 5.54 | 159.651 | 1.21 | 0.436 | 0.15 | 0.0 | 0.0 | 0.0 | 51.665 | 1.793 | 0.14 | 0.0 | 1.02 | 0.0 | 1.06 | 4.33 | 0.0 | 0.0 | 0.0 | 0.06 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 34.870 | 28.075 | 0.0 | 1.06 | 0.0 | 0.04 | 0.0 | 0.0 | 64.372217 | 0.025306 |
| 143 | Afghanistan | 2017 | AFG | 35688941.0 | 6.516928e+10 | 0.0 | 0.0 | 126.98 | 0.0 | 0.11 | 0.000 | 0.000 | 5.87 | 164.477 | 1.26 | 0.560 | 0.17 | 0.0 | 0.0 | 0.0 | 0.000 | 0.000 | 0.16 | 0.0 | 1.05 | 0.0 | 1.09 | 4.61 | 0.0 | 0.0 | 0.0 | 0.06 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.305 | 36.517 | 0.0 | 1.09 | 0.0 | 0.04 | 0.0 | 0.0 | 65.169282 | 0.012382 |
| 144 | Afghanistan | 2018 | AFG | 36743040.0 | 6.599674e+10 | 0.0 | 0.0 | 153.85 | 0.0 | 0.12 | 0.000 | 0.000 | 6.16 | 167.651 | 1.17 | 0.704 | 0.20 | 0.0 | 0.0 | 0.0 | 0.000 | 0.000 | 0.18 | 0.0 | 0.93 | 0.0 | 0.97 | 4.99 | 0.0 | 0.0 | 0.0 | 0.08 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 31.843 | 46.493 | 0.0 | 0.97 | 0.0 | 0.04 | 0.0 | 0.0 | 65.996739 | 0.012697 |
| 145 | Afghanistan | 2019 | AFG | 37856125.0 | 7.308570e+10 | 0.0 | 0.0 | 116.44 | 0.0 | 0.08 | 0.000 | 0.000 | 6.37 | 168.269 | 1.46 | 0.645 | 0.18 | 0.0 | 0.0 | 0.0 | 0.000 | 0.000 | 0.17 | 0.0 | 1.22 | 0.0 | 1.28 | 4.91 | 0.0 | 0.0 | 0.0 | 0.10 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 38.567 | 47.112 | 0.0 | 1.28 | 0.0 | 0.06 | 0.0 | 0.0 | 73.085702 | 0.107414 |

</div>

In this code cell I removed any columns that I wasn’t going to use
simply to make the computing faster. Removing those columns made the
outputs much easier to read. I removed many columns that related to the
level per capita or the percent of the total energy use.

I also created a new dataframe with the window specified to be between
1990 and 2020. I picked that window based on the availability of data in
the dataset. The time periods represented in the data were generally
from 1950, however the data reported was spotty at best that far back.
However, starting in 1990, there was a major improvement in the data
quantity. By specifying that window I was able to glean more from each
of the countries. Lastly I would note that I decided to fill any NaN
values with a 0 to simplify calculations. If a country did not have any
values for the time period, I treated that as having zero usage.

### Create variables for whether or not an energy type is used

``` python
data_window["mavg"] = data_window["gdp_growth"].rolling(window = 31).mean()

data_window["green_score"] = (data_window["renewables_consumption"] / data_window["primary_energy_consumption"])

data_window["green_score"]

data_window["solar_dummy"] = (data_window["solar_electricity"] > 0).astype(int)

data_window["wind_dummy"] = (data_window["wind_electricity"] > 0).astype(int)

data_window["renewables_dummy"] = (data_window["renewables_electricity"] > 0).astype(int)

data_window["nuclear_dummy"] = (data_window["nuclear_electricity"] > 0).astype(int)

data_window["hydro_dummy"] = (data_window["hydro_electricity"] > 0).astype(int)

data_window["gas_dummy"] = (data_window["gas_electricity"] > 0).astype(int)

data_window["fossil_dummy"] = (data_window["fossil_electricity"] > 0).astype(int)

data_window["coal_dummy"] = (data_window["coal_electricity"] > 0).astype(int)

data_window["biofuel_dummy"] = (data_window["biofuel_electricity"] > 0).astype(int)

data_window["energy_mix"] = data_window["biofuel_dummy"] +data_window["coal_dummy"] + data_window["fossil_dummy"] + data_window["hydro_dummy"] + data_window["nuclear_dummy"] + data_window["gas_dummy"] + data_window["renewables_dummy"] + data_window["wind_dummy"] + data_window["solar_dummy"]
```

In this code cell I added several binary columns to the dataframe
because I wanted to create the variable “energy_mix.” By creating that
variable, we are able to look at how many energy types a country has
used over the years. My intuition led me to say that recently, a
country’s energy_mix value would likely have increased because of the
emphasis on renewables and sustainable practices.

I also created a “renewables_dummy” which takes the total amount of
renewable consumption from the total consumption in a country. The
variable is shown as a percentage and it should be noted that several of
the values are “0.” This could be because there are no renewables
represented in the dataset, but it could also be because countries did
not report any of their renewable use.

``` python
group_data = data_window.sort_values(["country", "year"]).groupby("country")
group_data.head(2)
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | country | year | iso_code | population | gdp | biofuel_consumption | biofuel_electricity | carbon_intensity_elec | coal_consumption | coal_electricity | coal_prod_per_capita | coal_production | electricity_demand | electricity_demand_per_capita | electricity_generation | energy_per_gdp | fossil_electricity | fossil_fuel_consumption | gas_consumption | gas_electricity | gas_prod_per_capita | gas_production | greenhouse_gas_emissions | hydro_consumption | hydro_electricity | low_carbon_consumption | low_carbon_electricity | net_elec_imports | nuclear_consumption | nuclear_electricity | oil_consumption | oil_electricity | oil_prod_per_capita | oil_production | other_renewable_consumption | other_renewable_electricity | other_renewable_exc_biofuel_electricity | per_capita_electricity | primary_energy_consumption | renewables_consumption | renewables_electricity | solar_consumption | solar_electricity | wind_consumption | wind_electricity | gdp_billions | gdp_growth | mavg | green_score | solar_dummy | wind_dummy | renewables_dummy | nuclear_dummy | hydro_dummy | gas_dummy | fossil_dummy | coal_dummy | biofuel_dummy | energy_mix |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 116 | Afghanistan | 1990 | AFG | 12045664.0 | 1.306598e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 50.607 | 0.610 | 0.0 | 0.0 | 0.000 | 2.311 | 0.0 | 0.000 | 0.000 | 0.0 | 2651.658 | 31.941 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 30.197 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 13.065984 | -0.031396 | NaN | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 117 | Afghanistan | 1991 | AFG | 12238879.0 | 1.204736e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 44.590 | 0.546 | 0.0 | 0.0 | 0.000 | 1.037 | 0.0 | 0.000 | 0.000 | 0.0 | 276.030 | 3.378 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 12.497 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 12.047362 | -0.077960 | NaN | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 613 | Albania | 1990 | ALB | 3277965.0 | 1.294785e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 1728.961 | 5.667 | 0.0 | 0.0 | 0.000 | 2.153 | 0.0 | 0.000 | 0.000 | 0.0 | 843.416 | 2.765 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 6178.070 | 20.251 | 0.0 | 0.0 | 0.0 | 0.00 | 27.881 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 12.947849 | 0.026221 | 0.069525 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 614 | Albania | 1991 | ALB | 3282608.0 | 9.375857e+09 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 906.192 | 2.975 | 0.0 | 0.0 | 0.000 | 2.246 | 0.0 | 0.000 | 0.000 | 0.0 | 466.455 | 1.531 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 3907.243 | 12.826 | 0.0 | 0.0 | 0.0 | 0.00 | 21.060 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 9.375857 | -0.275875 | 0.063140 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 738 | Algeria | 1990 | DZA | 25375815.0 | 1.178432e+11 | 0.0 | 0.0 | 0.0 | 7.664 | 0.0 | 3.109 | 0.079 | 0.0 | 0.0 | 16.104 | 2.673 | 0.0 | 314.575 | 195.099 | 0.0 | 20356.773 | 516.570 | 0.0 | 0.375 | 0.135 | 0.375 | 0.135 | 0.0 | 0.0 | 0.0 | 111.812 | 0.0 | 26744.930 | 678.674 | 0.0 | 0.0 | 0.0 | 634.62 | 314.974 | 0.375 | 0.135 | 0.0 | 0.0 | 0.0 | 0.0 | 117.843180 | -0.016026 | 0.032401 | 0.001191 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 2 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 23001 | Yemen | 1991 | YEM | 14430205.0 | 4.717444e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.000 | 1.032 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 7595.245 | 109.601 | 0.0 | 0.0 | 0.0 | 0.00 | 48.701 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 47.174437 | 0.048996 | 0.063994 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 23217 | Zambia | 1990 | ZMB | 7786163.0 | 1.025134e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 420.314 | 3.273 | 0.0 | 0.0 | 0.000 | 1.669 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 17.112 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 10.251342 | 0.089237 | 0.015414 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 23218 | Zambia | 1991 | ZMB | 7981653.0 | 1.050913e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 451.182 | 3.601 | 0.0 | 0.0 | 0.000 | 1.506 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 15.824 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 10.509128 | 0.025146 | 0.014644 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 23342 | Zimbabwe | 1990 | ZWE | 10137287.0 | 2.193705e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 4068.606 | 41.245 | 0.0 | 0.0 | 0.000 | 2.442 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 53.579 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 21.937055 | 0.019259 | 0.062321 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 23343 | Zimbabwe | 1991 | ZWE | 10404820.0 | 2.318986e+10 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 4050.480 | 42.145 | 0.0 | 0.0 | 0.000 | 2.388 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.000 | 0.000 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.000 | 0.0 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.00 | 55.381 | 0.000 | 0.000 | 0.0 | 0.0 | 0.0 | 0.0 | 23.189858 | 0.057109 | 0.063352 | 0.000000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

<p>330 rows × 59 columns</p>
</div>

In this code chunk, I created a grouping of the countries. I wanted to
create this because there are 31 years in the dataset for the countries
and I wanted to analyze each of the countries compared to themselves
rather than each other.

### Create a regression that is just renewables vs fossil

``` python
reg = sm.formula.ols('gdp_billions ~ fossil_electricity + renewables_electricity', data = data_window).fit()

reg.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | gdp_billions     | R-squared:          | 0.932     |
| Model:            | OLS              | Adj. R-squared:     | 0.932     |
| Method:           | Least Squares    | F-statistic:        | 3.499e+04 |
| Date:             | Thu, 03 Dec 2026 | Prob (F-statistic): | 0.00      |
| Time:             | 21:43:14         | Log-Likelihood:     | -37886.   |
| No. Observations: | 5079             | AIC:                | 7.578e+04 |
| Df Residuals:     | 5076             | BIC:                | 7.580e+04 |
| Df Model:         | 2                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|                        |          |         |         |          |         |         |
|------------------------|----------|---------|---------|----------|---------|---------|
|                        | coef     | std err | t       | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept              | 106.3521 | 6.080   | 17.491  | 0.000    | 94.432  | 118.272 |
| fossil_electricity     | 4.2756   | 0.032   | 133.653 | 0.000    | 4.213   | 4.338   |
| renewables_electricity | 2.2417   | 0.111   | 20.172  | 0.000    | 2.024   | 2.460   |

|                |          |                   |            |
|----------------|----------|-------------------|------------|
| Omnibus:       | 3227.789 | Durbin-Watson:    | 0.118      |
| Prob(Omnibus): | 0.000    | Jarque-Bera (JB): | 495826.987 |
| Skew:          | 2.045    | Prob(JB):         | 0.00       |
| Kurtosis:      | 51.231   | Cond. No.         | 352\.      |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

``` python
reg_1 = sm.formula.ols('gdp_billions ~ green_score + oil_consumption', data = data_window).fit()

reg_1.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | gdp_billions     | R-squared:          | 0.867     |
| Model:            | OLS              | Adj. R-squared:     | 0.867     |
| Method:           | Least Squares    | F-statistic:        | 1.652e+04 |
| Date:             | Thu, 03 Dec 2026 | Prob (F-statistic): | 0.00      |
| Time:             | 21:43:14         | Log-Likelihood:     | -39474.   |
| No. Observations: | 5062             | AIC:                | 7.895e+04 |
| Df Residuals:     | 5059             | BIC:                | 7.897e+04 |
| Df Model:         | 2                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|                 |          |         |         |          |         |         |
|-----------------|----------|---------|---------|----------|---------|---------|
|                 | coef     | std err | t       | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept       | 27.9600  | 9.382   | 2.980   | 0.003    | 9.567   | 46.353  |
| green_score     | 343.9643 | 75.709  | 4.543   | 0.000    | 195.542 | 492.387 |
| oil_consumption | 1.6044   | 0.009   | 180.935 | 0.000    | 1.587   | 1.622   |

|                |          |                   |             |
|----------------|----------|-------------------|-------------|
| Omnibus:       | 6007.204 | Durbin-Watson:    | 0.156       |
| Prob(Omnibus): | 0.000    | Jarque-Bera (JB): | 3184974.198 |
| Skew:          | 5.662    | Prob(JB):         | 0.00        |
| Kurtosis:      | 125.362  | Cond. No.         | 8.91e+03    |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.<br/>[2] The condition number is large, 8.91e+03. This might indicate that there are<br/>strong multicollinearity or other numerical problems.

Above are two basic regressions. Both of them are scoped to test the
magnitude to which gdp is a function of green vs oil or other fossil
fuels. The regressions are very similar, however gdp billions sees a
bigger jump per unit increase in green_score than the other three
variables.

### Create a graph of GDP and energy mix

``` python
sns.scatterplot(data=data_window, x="gdp_billions", y="energy_mix", hue="country", legend = False)
plt.title("GDP as A Function of Renewables Consumption")
plt.xlabel("GDP in Billions")
plt.ylabel("Energy Mix")
```

![](readme_files/figure-commonmark/cell-9-output-1.png)

This is a graph to show the total amount of GDP by energy mix. I did not
include the countries in the legend because it made the graph very
difficult to read, however it is interesting to see that the countries
who have incorporated more types of energy in their yearly use see an
increase in their GDP. This is worth noting because more developed
countries will likely have more energy types, so I wanted to look at the
number of countries rather. There are significantly more countries that
have adopted renewable energy sources than those who have not, and there
appears to be a connection with those countries and a higher GDP.

Originally I tried to remove the legend by leaving it out of the graph,
but it was automatically included. The Seaborn manual had a code to
remove the legend entirely, which is why I added “legend = False” to the
end of the plot code.

### Create a graph

``` python
sns.scatterplot(data=data_window, x="year", y="green_score", hue="country", legend = False)
plt.title("Green Score By Year")
plt.xlabel("Year")
plt.ylabel("Green Score")
```

![](readme_files/figure-commonmark/cell-10-output-1.png)

This is a graph where we can observe a country’s green score over time.
Similar to my earlier intuition I would expect the scores to increase
over time, which they seem to do just slightly. We do not observe a
strong shift in the plotted data, however the variation appears to be
much higher at the end of the window than it did at the beginning.

## Run a regression to see how renewable energy types and gas/oil affect gdp

``` python
i = data_window['country'].unique()[4]

ols_reg = sm.formula.ols(
    'gdp_billions ~ green_score + oil_consumption', 
    data = data_window[data_window['country'] == i]
).fit()

ols_reg.summary()

reg_summary = ols_reg.summary()
```

These regressions should be interpreted in terms of a country’s GDP in
Billions (represented by the gdp_billions column). In the case above,
Angola is represented. We interpret the regression results to mean that
per one unit increase in oil consumption, we expect a \$3.0764 billion
increase in the country’s GDP. Angola is an interesting case study
however because their GDP is expected to increase by \$1874 per one unit
increase in green energy consumption.

``` python
coefficient_list = []

for i in data_window['country'].unique():
    ols_reg = sm.formula.ols(
        'gdp_billions ~ green_score + oil_consumption', 
        data = data_window[data_window['country'] == i]
    ).fit()
    
    output = pd.DataFrame({
        'country': [i],
        'green_score': [ols_reg.params['green_score']], 
        'oil_consumption': [ols_reg.params['oil_consumption']], 
        'r_squared': [ols_reg.rsquared]
    })

    coefficient_list.append(output)
```

``` python
coefficient_list = pd.concat(coefficient_list)
coefficient_list.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|     | country     | green_score | oil_consumption | r_squared     |
|-----|-------------|-------------|-----------------|---------------|
| 0   | Afghanistan | 0.000000    | 0.000000        | 0.000000e+00  |
| 0   | Albania     | 0.000000    | 0.000000        | 0.000000e+00  |
| 0   | Algeria     | 324.615826  | 3.237372        | 9.478198e-01  |
| 0   | Angola      | 0.000000    | 0.000000        | -2.220446e-16 |
| 0   | Argentina   | 1874.102291 | 3.076423        | 8.558475e-01  |

</div>

This is a concatonation of the above for loop results. From this we can
see each countries green score and oil consumption score along with the
R-squared value. All of these scores are indicative of how much of each
countries energy is sourced by renewable variables vs oil consumption.
The new dataframe, coefficient_list, only has a few columns but it
begins to answer the question of how energy types effect a countries
GDP. We are able to compare the green score and oil consumption for the
country in a point in time, along with the R-squared value. There are
also several instances where one of the coefficients is zero. That is
either because the dataset did not report any values or becuase there
was no usage.

One caveat that I would note for the work described above is that the
sample sizes will vary and there is going to be multicollinearity in any
models that have oil, fossil fuels or natural gas included becaseu they
are derived from the same source. The same should be noted for any
calculations with any calculations that contain hydro, wind, solar or
other renewable sources.
