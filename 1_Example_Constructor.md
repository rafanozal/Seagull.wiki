The simplicity and robustness of the constructor make this package exceptionally user-friendly and forgiving, especially beneficial for users who may not always have perfectly formatted data. This feature ensures that users can focus more on their analysis and less on managing data irregularities, thereby enhancing overall productivity and data handling efficiency.

Let's start the tutorial!

You can find this code in [1_Example_Constructor.py](../blob/master/1_Example_Constructor.py)

## Basic examples

### 1.- Creating a Seagull object

A Seagull object is initialized as any other object in Python, using the constructor with "Seagull()". You don't need to specify, rows, columns, or data types. The default option makes 3 rows x 4 columns data frame with all the columns assigned to float types, and all of them initialized at 0.0 value:

```python
    print("---------------------------------------------------------------")
    print(" BASIC EXAMPLES ")
    print("---------------------------------------------------------------")

    print("---------------------------------------------------------------")
    print(" 1.- Creating a Seagull object")
    print("---------------------------------------------------------------")
    print()

    # Create the object
    my_dF = Seagull()

    # Print only the data (all of it by default)
    print(my_dF)
```

```python
     0    1    2    3
0  0.0  0.0  0.0  0.0
1  0.0  0.0  0.0  0.0
2  0.0  0.0  0.0  0.0
```

We will see more complex string representation options in our example series (TODO FILL THIS) where you can adjust the strings and printing to your liking. In the meantime, I will show you how to print a complete overview of the object that gives you a complete insight into the relevant information. This is the dimensions, data types, and column names for all columns, and a preview of the data:

```python
    # Print the overview of the data which includes dimensions,
    # datatypes and a preview of the data (5 rows by default)
    print()
    print(my_dF.str_overview())
```
This will show you the dimension (" rows x columns: "), and the datatypes in "Datatypes:" where you will see the column index first, the column name next, and the column type afterward. It ends with a "Preview" of the data. By default, it shows the same as head() with 5 rows and all the columns:

```python
---------------
 rows x columns: 3 x 4
---------------
 Datatypes:    
     0 | 0 : float64
     1 | 1 : float64
     2 | 2 : float64
     3 | 3 : float64
---------------
    Preview    
---------------
     0    1    2    3
0  0.0  0.0  0.0  0.0
1  0.0  0.0  0.0  0.0
2  0.0  0.0  0.0  0.0
---------------
```

### 2.- Creating a Seagull object with given dimensions

A Seagull object can also be initialized with a given dimension, such as this:

```python
    print("---------------------------------------------------------------")
    print(" 2.- With given dimensions")
    print("---------------------------------------------------------------")
    print()

    my_dF = Seagull(5,4)
    print(my_dF)
```

Which will create this data:

```python
     0    1    2    3
0  0.0  0.0  0.0  0.0
1  0.0  0.0  0.0  0.0
2  0.0  0.0  0.0  0.0
3  0.0  0.0  0.0  0.0
4  0.0  0.0  0.0  0.0
```

### 3.- Creating a Seagull object with given dimensions and data types

A Seagull object can also be initialized with given datatypes. Such as this:

```python
    print("---------------------------------------------------------------")
    print(" 3.- With given dimensions and types")
    print("---------------------------------------------------------------")
    print()

    my_dF = Seagull(5,4, ["int","float","str", "date"])
    print(my_dF.str_overview())
```

Keep in mind that future versions of Pandas (2.2.0>) will not allow creating pandas without explicit datatypes declaration, as opposed to current versions in which automatic best casting is allowed. You might be noticing these warnings if you are using the current version of pandas in 2024:

```bash
FutureWarning: Setting an item of incompatible dtype is deprecated and will raise in a future error of pandas
```

In Seagull, the automatic datatype is float64, and you do not need to declare that:

```python
---------------
 rows x columns: 5 x 4
---------------
 Datatypes:    
     0 | 0 : int64
     1 | 1 : float64
     2 | 2 : object
     3 | 3 : datetime64[ns]
---------------
    Preview    
---------------
   0    1  2   3
0  0  0.0  0 NaT
1  0  0.0  0 NaT
2  0  0.0  0 NaT
3  0  0.0  0 NaT
4  0  0.0  0 NaT
---------------
```

### 4.- With types only and no dimensions"

You don't need to declare dimensions if you don't want to. The default dimensions are 3 rows and 4 columns. If you only give a row number, you still have four columns. If you declare the types only and not the column number, the column number will be adjusted automatically to the number of given types:

```python
    print("---------------------------------------------------------------")
    print(" 4.- With types only and no dimensions")
    print("---------------------------------------------------------------")
    print()

    my_dF = Seagull(10, dtypes = ["int","float","str", "date"])
    print(my_dF)
```

No column was given, but the default is 4 columns. Since you gave the list of dtypes, now the total columns are adjusted to the length of the given types.

```python
   0    1  2   3  4    5
0  0  0.0  0 NaT  0  0.0
1  0  0.0  0 NaT  0  0.0
2  0  0.0  0 NaT  0  0.0
3  0  0.0  0 NaT  0  0.0
4  0  0.0  0 NaT  0  0.0
5  0  0.0  0 NaT  0  0.0
6  0  0.0  0 NaT  0  0.0
7  0  0.0  0 NaT  0  0.0
8  0  0.0  0 NaT  0  0.0
9  0  0.0  0 NaT  0  0.0
```

### 5.- With incorrect types"

Wrong dtypes are ignored and set as float64 as default. In this example, we are doing two wrong things:

```python
    print("---------------------------------------------------------------")
    print(" 5.- With wrong types and less types than dimensions")
    print("---------------------------------------------------------------")
    print()
    
    my_dF = Seagull(5,4, ["WHAT?", "str", "date"])
    print(my_dF)
```

First, we are given "WHAT?" as a type, which doesn't exist. This will prompt a warning and change it to float instead. Secondly, we chose 4 columns in total, but we only gave 3 types. This will prompt another warning saying that we will use the last type ("date") to fill out the columns that are missing. In this case, one more column will be set to "date" type. 

```python
WARNING!: Fewer dtpyes than columns!

          I'm using the last one to fill the rest.

WARNING!: Uknown serie type (WHAT?), using float instead

     0  1   2   3
0  0.0  0 NaT NaT
1  0.0  0 NaT NaT
2  0.0  0 NaT NaT
3  0.0  0 NaT NaT
4  0.0  0 NaT NaT
```

### 6.- Incorrect types (con)

It might happen that you use too many types, such as this:

```python
    print("---------------------------------------------------------------")
    print(" 6.- With more types than dimensions")
    print("---------------------------------------------------------------")
    print()

    my_dF = Seagull(5,4, ["int","float","str", "date", "date"])
    print(my_dF)
```

```python
WARNING: More dtpyes than columns!

         I'm ignoring the extra ones.

   0    1  2   3
0  0  0.0  0 NaT
1  0  0.0  0 NaT
2  0  0.0  0 NaT
3  0  0.0  0 NaT
4  0  0.0  0 NaT
```
## Panda examples

### 7.- Creating from pandas dataframe

Since a Seagull links a panda as an underline data structure, is quite straightforward to create a Seagull object from a panda. However, the Python syntax doesn't allow for overriding constructors as C++ does. Twikking with the input parameters makes it possible to allow multiple definitions, but the base code is too complex already in order to allow for multiple construction definitions seeing so far.

For that reason, we can create it using a class method instead, like this:

```python
    print("---------------------------------------------------------------")
    print(" 7.- Creating from pandas dataframe")
    print("---------------------------------------------------------------")
    print()

    # Defining the data for each column
    data = {
        'ID': [1, 2, 3, 4, 5],                                                # Integer data
        'Weight': [60.5, 70.2, 55.9, 85.3, 68.7],                             # Float data
        'Birthday': pd.to_datetime(['1990-01-01', '1992-05-15', '1985-07-30',
                                    '1988-11-25', '1993-03-05']),             # Date data
        'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eva'],                  # String data
        'Nationality': pd.Categorical(['American', 'British', 'Canadian',
                                       'Dutch', 'Estonian'])                  # Categorical data
    }

    # Create DataFrame
    my_panda_df   = pd.DataFrame(data)

    # Convert to Seagull object
    my_seagull_dF = Seagull.from_pandasDF(my_panda_df)

    # Show the data
    print(my_seagull_dF)

```

This will make the following output:

```python
   ID  Weight   Birthday     Name Nationality
0   1    60.5 1990-01-01    Alice    American
1   2    70.2 1992-05-15      Bob     British
2   3    55.9 1985-07-30  Charlie    Canadian
3   4    85.3 1988-11-25    David       Dutch
4   5    68.7 1993-03-05      Eva    Estonian
```

As you can see, we initialized one of the columns to categorical data. We will describe categorical methods later in (TODO INCLUDE LINK).

### 8.- Creating from pandas series

A Seagull can also be initialized with only a Panda series. However, this can be interpreted in two ways. Do you want to make a DF of dimensions 1 x Length of the series? Or do you want to make a DF of the dimensions Length of the series x 1?

```python
    print("---------------------------------------------------------------")
    print(" 8.- Creating from pandas series")
    print("---------------------------------------------------------------")
    print()

    my_panda_series = my_panda_df['ID']

    my_seagull_dF   = Seagull.from_pandasSeries(my_panda_series)
    print(my_seagull_dF)
```

By default, we choose the second case, as the panda series comes with an explicitly declared type.

```python
   ID
0   1
1   2
2   3
3   4
4   5
```

However, you can transpose any Seagull object. This is not as simple as it sounds. Transpose of matrices when all columns have the same dtypes is trivial. But when mixed this might lead to unwanted or even impossible data castings.

This is the casting we provided in the transpose method, or any other method that needs casting. Original dtypes are the rows, and desired dtypes are the columns:


<style>
    .heatMap {
        width: 70%;
        text-align: center;
    }
    .heatMap th {
        background: #f0ffff;
        word-wrap: break-word;
        text-align: center;
    }
    .heatMap tr:nth-child(1) { background: red; }
    .heatMap tr:nth-child(2) { background: orange; }
    .heatMap tr:nth-child(3) { background: green; }
</style>

<div class="heatMap">

|               | Bool          | Int           | Float         | String        | Category      | Date          |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **Bool**          | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| **Int**           | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| **Float**         | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| **String**        | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| **Category**      | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| **Date**          | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |

</div>

```python
```

table.css3 tbody tr + tr td:nth-child(2) {
    background-color: red;
}


<table class="css3">
<thead>
<tr>
  <th>1</th>
  <th>2</th>
  <th>3</th>
</tr>
</thead>
<tbody>
<tr>
  <td>4</td>
  <td>5</td>
  <td>6</td>
</tr>
<tr>
  <td>7</td>
  <td>8</td>
  <td>9</td>
</tr>
</tbody>
</table>

We will see examples of dtypes castings in (TODO FILL CASTING CHAPTER)