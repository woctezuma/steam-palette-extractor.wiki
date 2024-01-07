### Top 100,000

This is a benchmark based on the ~ 100,000 apps, i.e. **without any constraint**, which leads to using all of the 17 gift wrappings.

For this benchmark with `optuna`, each trial requires ~ 12 seconds.

#### Using RGB

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
|          	|        	|          	|             	|            	|          	|             	|
|          	|        	|          	|             	|            	|          	|             	|

#### Using raw HSV

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
|          	|        	|          	|             	|            	|          	|             	|
|          	|        	|          	|             	|            	|          	|             	|

#### Using linearized HSV

| Exponent 	| Factor 	| Min Rank 	| Median Rank 	| Mean Rank  	| Max Rank 	| Score (sum) 	|
|----------	|--------	|----------	|-------------	|------------	|----------	|-------------	|
| 0.00     	| 0.00     	| 121     	| **4945**     	| **9410.24**  	| 37396     	| 51872.23     	|
|          	|        	|          	|             	|            	|          	|             	|
| 0.71     	| 0.05     	| **81**     	| 5736     	| 9678.59     	| **33018**    	| **48513.59** 	|
|          	|        	|          	|             	|            	|          	|             	|
