# **Class `WeightInitializer()`**

>Methods to initialize random value generated using different mathematical functions <br>
>Arguments: Takes 0 arguments


***

### Methods

##### `radomInitializer(min_f = 0, max_f = 1.0)`

Generate random number in range of given paramenter using basic calculation technique <br>
**Arguments:** <br>
>**_min_f_** (float) : The minimum value limit<br>
>**_max_f_** (float) : The maximum value limit<be>

**Returns:** <br>
>float

***

##### `NormalizedXavierWeightInitializer(col_size, n_of_preceding_nodes, n_of_proceding_node)`

Generate random numbers using Xavier weight initializer <br>
**Arguments:** <br>
>**_col_size_** (float) : the number of elements or weights to be generated since this will be a 1d array<br>
>**_n_of_preceding_nodes_** (Array) : The number of neurons where outputs will come from<br>
>**_n_of_proceding_node_** (Array) : The number of neurons that will accept the outputs from the preceding neuro<br>

**Returns:** <br>
>Array

***

