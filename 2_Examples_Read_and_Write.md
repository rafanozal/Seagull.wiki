
# Versatility, flexibility, and enhanced Syntax Consistency:

One of the standout features of this package is its versatility and flexibility in handling data. Unlike the traditional pandas DataFrame, where users need to manage different selectors like iloc, loc, and column names, this package introduces a unified approach. It consistently uses the [] operator, allowing users to input any combination of indices, column names, slices (ie 1:5), or boolean arrays. The package intelligently interprets these inputs to perform the desired operation, significantly simplifying the syntax and making the code more intuitive.

The package maintains a high level of syntax consistency, making it easier for users to learn and apply its functions without constantly referring to documentation. This consistency ensures that once users are familiar with the basic operations, they can effortlessly apply their knowledge to more complex tasks without encountering unexpected behaviors or having to learn new patterns for different types of data access.

Let's see some examples! You can find these in [2_Examples_Read_and_Write.py](../blob/master/2_Examples_Read_and_Write.py)

## 0 - Creating a Seagull object

Let's start by creating an empty Seagull with arbitrary row and column names.
Notice that column "D" repeat several times in a non-consecutive way.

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

```python
```

```python
```

```python
```