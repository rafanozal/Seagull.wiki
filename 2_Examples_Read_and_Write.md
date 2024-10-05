
# Versatility, flexibility, and enhanced R/W Syntax Consistency:

One of the standout features of this package is its versatility and flexibility in handling data. Unlike the traditional pandas DataFrame, where users need to manage different selectors like iloc, loc, and column names, this package introduces a unified approach. It consistently uses the [] operator, allowing users to input any combination of indices, column names, slices (ie 1:5), or boolean arrays. The package intelligently interprets these inputs to perform the desired operation, significantly simplifying the syntax and making the code more intuitive.

The package maintains a high level of syntax consistency, making it easier for users to learn and apply its functions without constantly referring to documentation. This consistency ensures that once users are familiar with the basic operations, they can effortlessly apply their knowledge to more complex tasks without encountering unexpected behaviors or having to learn new patterns for different types of data access.

Let's see some examples! You can find these in [2_Examples_Read_and_Write.py](../blob/master/2_Examples_Read_and_Write.py)

## Assigning values

### 0 - Creating a Seagull object

Let's start by creating an empty Seagull with arbitrary row and column names.
Notice that column "D" repeats several times in a non-consecutive way.

```python
        print("---------------------------------------------------------------")
        print(" 0.- Creating a Seagull object")
        print("---------------------------------------------------------------")
        print()

        # Create a new DF
        my_df = Seagull(10,7, ["int","float","str", "date","date", "int", "date"])

        # Rename columns
        my_df.rename_columns(["A","B","C","D","D","E","D"])
        my_df.rename_rows(["一","二","三","四","五","六","七", "八", "九", "十"])

        print(my_df)
```

The data frame is currently in this state:

```python
---------------
 rows x columns: 10 x 7
---------------
 Datatypes:    
     0 | A : int64
     1 | B : float64
     2 | C : object
     3 | D : datetime64[ns]
     4 | D : datetime64[ns]
     5 | E : int64
     6 | D : datetime64[ns]
---------------
    Preview    
---------------
   A    B  C   D   D  E   D
一  0  0.0  0 NaT NaT  0 NaT
二  0  0.0  0 NaT NaT  0 NaT
三  0  0.0  0 NaT NaT  0 NaT
四  0  0.0  0 NaT NaT  0 NaT
五  0  0.0  0 NaT NaT  0 NaT
---------------
```

### 1.- Setting individual cells values

The data types are not going to change for this example. To avoid clustering, we will show the data content from now on.

Let's do something easy, just change individual cells' values:

```python
        print("---------------------------------------------------------------")
        print(" 1.- Setting individual cells values")
        print("---------------------------------------------------------------")
        print()

        my_df[0,0]   = 1
        my_df[0,1]   = 1.0
        my_df[0,2]   = "one"
        my_df[0,3]   = pd.to_datetime('01/20/2001')

        print(my_df)
```

As you can see, row 0 columns from A 0 to 3 have all changed to values similar to "1".

```python
   A    B    C          D   D  E   D
一  1  1.0  one 2001-01-20 NaT  0 NaT
二  0  0.0    0        NaT NaT  0 NaT
三  0  0.0    0        NaT NaT  0 NaT
四  0  0.0    0        NaT NaT  0 NaT
五  0  0.0    0        NaT NaT  0 NaT
```

### 2.- Setting individual cells values by column name

Mixing indexes and column names is also allowed:

```python
        print("---------------------------------------------------------------")
        print(" 2.- Setting individual cells values by column name")
        print("---------------------------------------------------------------")
        print()

        my_df[1,"A"] = 2
        my_df[1,"B"] = 2.0
        my_df[1,"C"] = "two"
        my_df[1,"D"] = pd.to_datetime('02/20/2002')

        print(my_df)
```

We obtained a similar result, changing row 1 in columns A to D to the "2" value. But notice that the column "D" is ambiguous! there are several columns named "D". All changed values.

If you wish to avoid this behavior, a great practice in data analysis is naming your columns with unique variables 👏. Or identify them by index as before 🤗.

```python
   A    B    C          D          D  E          D
一  1  1.0  one 2001-01-20        NaT  0        NaT
二  2  2.0  two 2002-02-20 2002-02-20  0 2002-02-20
三  0  0.0    0        NaT        NaT  0        NaT
四  0  0.0    0        NaT        NaT  0        NaT
五  0  0.0    0        NaT        NaT  0        NaT
```

### 3.- Accessing data with integer and arbitrary booleans

Sometimes you will like to do filtering by boolean logic. For example, find all rows where AGE == 25 or columns that follow a particular regular expression. In that case, you would like to do boolean filtering, like this:

```python
        print("---------------------------------------------------------------")
        print(" 3.- Accessing data with both integer and arbitrary booleans")
        print("     filters, at the same time!")
        print("---------------------------------------------------------------")
        print()

        my_df[2 , [True, False, False, False, False, True, False ] ] = 3

        print(my_df)
```

In our case, for row 2 only, we selected columns that are of integer type and set them to 3. Let's see the results:

```python
   A    B    C          D          D  E          D
一  1  1.0  one 2001-01-20        NaT  0        NaT
二  2  2.0  two 2002-02-20 2002-02-20  0 2002-02-20
三  3  0.0    0        NaT        NaT  3        NaT
四  0  0.0    0        NaT        NaT  0        NaT
五  0  0.0    0        NaT        NaT  0        NaT
```

### 4.- Setting individual cells values by row name

A less common operation is to select rows by their name. Usually, we would just leave them named from 0 to N. In this example, we named with Unicode symbols from "一"(1) to "十"(10). But remember, row indexes, the same as column indexes, start with zero!

In this example, we change columns "四"(4) to "七"(7) to the value "four" of the different types. But notice that we change the columns in each line so the numbers are written in a diagonal from top to bottom.

```python
        print("---------------------------------------------------------------")
        print(" 4.- Setting individual cells values by row name")
        print("     in diagonal fashion")
        print("---------------------------------------------------------------")
        print()

        my_df["四",0]   = 4
        my_df["五",1]   = 4.0
        my_df["六",2]   = "four"
        my_df["七",3]   = pd.to_datetime('04/04/2004')

        print(my_df.print_all_data())
```

Let's see the results. We are modifying values beyond the default top 5 rows short view, so we will display the complete data frame instead of the first 5 columns.

```python
   A    B     C          D          D  E          D
一  1  1.0   one 2001-01-20        NaT  0        NaT
二  2  2.0   two 2002-02-20 2002-02-20  0 2002-02-20
三  3  0.0     0        NaT        NaT  3        NaT
四  4  0.0     0        NaT        NaT  0        NaT
五  0  4.0     0        NaT        NaT  0        NaT
六  0  0.0  four        NaT        NaT  0        NaT
七  0  0.0     0 2004-04-04        NaT  0        NaT
八  0  0.0     0        NaT        NaT  0        NaT
九  0  0.0     0        NaT        NaT  0        NaT
十  0  0.0     0        NaT        NaT  0        NaT
```

### 5.- Accessing data with two lists of booleans filters

The rest of the examples will be about boolean filtering and slicing.
Now we are going to use boolean filtering with both rows and columns at the same time:

```python
        print("---------------------------------------------------------------")
        print(" 5.- Accessing data with lists of arbitrary booleans filters")
        print("---------------------------------------------------------------")
        print()

        my_df[[False, False, False, False, True, True, False, False, False, False ] , [True, False, False, False, False, True, False ] ] = 5

        print(my_df)
```

This changes both rows 4 and 5, which coincide with both columns 0 and 5, to the value 5.

```python
   A    B    C          D          D  E          D
一  1  1.0  one 2001-01-20        NaT  0        NaT
二  2  2.0  two 2002-02-20 2002-02-20  0 2002-02-20
三  3  0.0    0        NaT        NaT  3        NaT
四  4  0.0    0        NaT        NaT  0        NaT
五  5  4.0    0        NaT        NaT  5        NaT
```

### 6.- Accessing data with variables

Of course, the boolean list doesn't need to be called into the function directly, you can save it into another variable and apply that. This is a convenient way of filtering. In this example, we change rows 6 and 7 into the value 6.

```python
        print("---------------------------------------------------------------")
        print(" 6.- Accessing data with variables with the lists instead")
        print("---------------------------------------------------------------")
        print()

        my_row_filter    = [False, False, False, False, False, False, True, True, False, False]
        my_column_filter = [True, False, False, False, False, True, False ]
        my_df[ my_row_filter, my_column_filter  ] = 6
```

### 7.- Accessing data with np.arrays

Sometimes, the internal representation of Panda data frames works with np.arrays rather than lists. This package uses Panda for the underlying data structure, so those types of variables are also valid. Here we use them to change rows 8 and 9 to the value seven:


```python

        print("---------------------------------------------------------------")
        print(" 7.- Accessing data with arbritrary np.arrays")
        print("---------------------------------------------------------------")
        print()

        my_row_filter    = np.array([False, False, False, False, False, False, False, False, True, True])
        my_column_filter = np.array([True, False, False, False, False, True, False ])
        my_df[ my_row_filter, my_column_filter  ] = 7

```

### 8.- Setting values with combinations of symbols

Finally, let's see some examples of flexibility, where combinations of different syntaxes and datatypes are used. In this example we use [slice, boolean list] , column name, [slice , index], [index, slice] and [slice , slice] to change a few values to 8.

```python
        print("---------------------------------------------------------------")
        print(" 8.- Setting several values with combinations of symbols")
        print("---------------------------------------------------------------")
        print()

        my_df[2:4,my_column_filter] = 8
        my_df["B"]     = 8.0
        my_df[1:3,2]   = "eight"
        my_df[0,3:5]   = pd.to_datetime('08/28/2088')
        my_df[3:5,3:5] = pd.to_datetime('08/28/2088')

        print(my_df.print_all_data())
```

Here is the final state of our data frame:

```python
   A    B      C          D          D  E          D
一  1  8.0    one 2088-08-28 2088-08-28  0        NaT
二  2  8.0  eight 2002-02-20 2002-02-20  0 2002-02-20
三  8  8.0  eight        NaT        NaT  8        NaT
四  8  8.0      0 2088-08-28 2088-08-28  8        NaT
五  5  8.0      0 2088-08-28 2088-08-28  5        NaT
六  5  8.0   four        NaT        NaT  5        NaT
七  6  8.0      0 2004-04-04        NaT  6        NaT
八  6  8.0      0        NaT        NaT  6        NaT
九  7  8.0      0        NaT        NaT  7        NaT
十  7  8.0      0        NaT        NaT  7        NaT
```

## Reading values

### 1.- By indexes

Reading values follow the same syntax as writing values. For example, by indexing both row and column:

```python
        print("---------------------------------------------------------------")
        print(" 1.- By indexes")
        print("---------------------------------------------------------------")
        print()

        my_value_01 = my_df[0,0]
        my_value_02 = my_df[0,1]
        my_value_03 = my_df[0,2]
        my_value_04 = my_df[0,3]

        print(my_value_01)
        print(my_value_02)
        print(my_value_03)
        print(my_value_04)
```

```python
1
8.0
one
2088-08-28 00:00:00
```

Here we see how to mix row index and column name:

```python
        print("---------------------------------------------------------------")
        print(" 2.- By index and column name")
        print("---------------------------------------------------------------")
        print()

        my_value_05 = my_df[1,"A"]
        my_value_06 = my_df[1,"B"]
        my_value_07 = my_df[1,"C"]
        my_value_08 = my_df[1,"D"]

        print(my_value_05)
        print(my_value_06)
        print(my_value_07)
        print(my_value_08)
```

Notice that column "D" is a common name, so instead of returning a single date, it returns a data frame (dtype: object) with one row (Name: 二), which contains the three columns "D" available.

```python
2
8.0
eight
D    2002-02-20 00:00:00
D    2002-02-20 00:00:00
D    2002-02-20 00:00:00
Name: 二, dtype: object
```

```python
        print("---------------------------------------------------------------")
        print(" 3.- By index and bool list")
        print("---------------------------------------------------------------")
        print()

        my_value_09 = my_df[2 , [True, False, False, False, False, True, False ] ]

        print(my_value_09)
```

```python
A    8
E    8
Name: 三, dtype: object
```

```python
        print("---------------------------------------------------------------")
        print(" 4.- By row name and index")
        print("---------------------------------------------------------------")
        print()

        my_value_10 = my_df["四",0]
        my_value_11 = my_df["五",1]
        my_value_12 = my_df["六",2]
        my_value_13 = my_df["七",3]

        print(my_value_10)
        print(my_value_11)
        print(my_value_12)
        print(my_value_13)
```

```python
8
8.0
four
2004-04-04 00:00:00
```

```python
        print("---------------------------------------------------------------")
        print(" 5.- By bool lists")
        print("---------------------------------------------------------------")
        print()

        my_value_14 = my_df[[False, False, False, False, True, True, False, False, False, False ] , [True, False, False, False, False, True, False ] ]

        print(my_value_14)
```

```python
   A  E
五  5  5
六  5  5
```

```python
        print("---------------------------------------------------------------")
        print(" 6.- By np.arrays")
        print("---------------------------------------------------------------")
        print()

        my_value_15 = my_df[ my_row_filter, my_column_filter  ]

        print(my_value_15)
```

```python
   A  E
九  7  7
十  7  7
```

```python
        print("---------------------------------------------------------------")
        print(" 7.- By combination of symbols")
        print("---------------------------------------------------------------")
        print()

        my_value_16 = my_df[2:4,my_column_filter]
        my_value_17 = my_df["B"]
        my_value_18 = my_df[1:3,2]
        my_value_19 = my_df[0,3:5]
        my_value_20 = my_df[3:5,3:5]

        print()
        print(my_value_16)
        print()
        print(my_value_17)
        print()
        print(my_value_18)
        print()
        print(my_value_19)
        print()
        print(my_value_20)
        print()
```

```python
   A  E
三  8  8
四  8  8

一    8.0
二    8.0
三    8.0
四    8.0
五    8.0
六    8.0
七    8.0
八    8.0
九    8.0
十    8.0
Name: B, dtype: float64

二    eight
三    eight
Name: C, dtype: object

D    2088-08-28 00:00:00
D    2088-08-28 00:00:00
Name: 一, dtype: object

           D          D
四 2088-08-28 2088-08-28
五 2088-08-28 2088-08-28
```

```python
```

```python
```

## Copies

While Python does not support pointers like C++, you can achieve similar behavior by using mutable types within a DataFrame. This allows changes made to an object accessed from a DataFrame to be reflected within the DataFrame itself. However, this approach requires careful management of data types and an understanding of mutability in Python. For typical use cases involving standard data types (integers, floats, strings), it's more common to explicitly update the DataFrame when changes are needed.

So this code:

```python
        my_value_01 = 100
        print(my_df[0,0])
```

Will still return whatever value was in the data frame before the value change:

```python
1
```

However, there are common methods and tools used to integrate C++ with Python in cases where performance is critical, such as Cython, ctypes, CFFI (C Foreign Function Interface), pybind11, or Boost.Python.

## Limitations

Unfortunately, some ways of accessing data are not possible. For example, not using a slice before the comma is considered an error syntax by the Python interpreter and is not possible to implement it:

```python
    my_df[,1]
```

Column names and row names can have the same values. So accessing by one name only can be misleading. In Panda this is avoided by using "loc" and "iloc", such as this:

```python
df.loc[:,  'my_common_name']
df.iloc[:, 'my_common_name']
```

In our case, we avoided using any type of reference of loc or iloc to make the code more simple and readable. This makes this line code potentially be interpreted in two different ways:

```python
    my_df["my_common_name"]
```

In our implementation, this code returns columns only as it is the most common operation. If you wish to change it to rows, you need to add the slice for all columns, such as this:


```python
    my_df["my_common_name",:]
```

Maybe there's a panda way of accessing the data that you prefer to use. In that case you can access the panda object directly with:

```python
    my_panda_df = my_df.get_data()
```

Then you can work with my_panda_df as you see fit.

## Ask for more

Maybe you have a favorite way of accessing data that I missed? Please suggest it at:

## Bugging around

Maybe you found an inconsistency or bug in one of the implemented methods. Please report the bug at:
