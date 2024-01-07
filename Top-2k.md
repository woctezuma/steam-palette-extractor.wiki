### Top 2,000

This is a benchmark based on the top 2,000 popular apps, which leads to using 11 gift wrappings out of 17.

For this benchmark with `optuna`, each trial requires 2 to 3 seconds.

#### Using RGB

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
| 0.00     	| 0.00     	| **1**     	| 142     	| 411.82     	| 1308     	| 1862.82     	|
|          	|        	|          	|             	|            	|          	|             	|
| 0.18    	| 0.98     	| **1**     	| 132     	| 428.00     	| 1400     	| 1961.00     	|
|          	|        	|          	|             	|            	|          	|             	|

#### Using raw HSV

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
| 0.00     	| 0.00     	| 2     	| 87     	| 280.09     	| 1063     	| 1432.09     	|
|          	|        	|          	|             	|            	|          	|             	|
| 0.29     	| 0.42     	| 2     	| **79**     	| 306.18     	| 1145     	| 1532.18     	|
| 0.28     	| 0.76     	| **1**     	| 82     	| 314.00     	| 1175     	| 1572.00     	|
|          	|        	|          	|             	|            	|          	|             	|

#### Using linearized HSV

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
| 0.00     	| 0.00   	| 2          	| 178         	| 263.45 	| 691      	| 1134.45     	|
|          	|        	|          	|             	|            	|          	|             	|
| 0.01     	| 0.03          | 2             | 178           | **263.36**    | 690           | 1133.36       |
| 0.90          | 0.04          | 2             | 169           | 273.73        | **604**       | 1048.73       |
| 0.74     	| 0.05     	| 2     	| 169     	| 273.64     	| **604**     	| 1048.64     	|
| 0.49     	| 0.08     	| 2     	| 168     	| 273.45     	| 605    	| **1048.45**   |
|          	|        	|          	|             	|            	|          	|             	|