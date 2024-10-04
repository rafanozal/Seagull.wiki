
# Versatility, flexibility, and enhanced Syntax Consistency:

One of the standout features of this package is its versatility and flexibility in handling data. Unlike the traditional pandas DataFrame, where users need to manage different selectors like iloc, loc, and column names, this package introduces a unified approach. It consistently uses the [] operator, allowing users to input any combination of indices, column names, slices (ie 1:5), or boolean arrays. The package intelligently interprets these inputs to perform the desired operation, significantly simplifying the syntax and making the code more intuitive.

The package maintains a high level of syntax consistency, making it easier for users to learn and apply its functions without constantly referring to documentation. This consistency ensures that once users are familiar with the basic operations, they can effortlessly apply their knowledge to more complex tasks without encountering unexpected behaviors or having to learn new patterns for different types of data access.

Let's see some examples! You can find these in [2_Examples_Read_and_Write.py](../blob/master/2_Examples_Read_and_Write.py)

```python
        # Create a new DF
        my_df = Seagull(10,7, ["int","float","str", "date","date", "int", "date"])

        # Rename columns
        my_df.rename_columns(["A","B","C","D","D","E","D"])
        my_df.rename_rows(["一","二","三","四","五","六","七", "八", "九", "十"])

        # (1) Set a few individual cell values
        my_df[0,0]   = 1
        my_df[0,1]   = 1.0
        my_df[0,2]   = "one"
        my_df[0,3]   = pd.to_datetime('01/20/2001')

        # (2)  Set individual cells by column name
        my_df[1,"A"] = 2
        my_df[1,"B"] = 2.0
        my_df[1,"C"] = "two"
        my_df[1,"D"] = pd.to_datetime('02/20/2002')

        # (3)  Set individual cells by a list of bools (list and np.arrays)
        my_df[2 , [True, False, False, False, False, True, False ] ] = 3

        # (4)  Set a few individual cell values in a diagonal fashion
        my_df["四",0]   = 4
        my_df["五",1]   = 4.0
        my_df["六",2]   = "four"
        my_df["七",3]   = pd.to_datetime('04/04/2004')

        # (5)  Set individual cells by a list of bools
        my_df[[False, False, False, False, True, True, False, False, False, False ] , [True, False, False, False, False, True, False ] ] = 5

        # (6)  With variables as list
        my_row_filter    = [False, False, False, False, False, False, True, True, False, False]
        my_column_filter = [True, False, False, False, False, True, False ]
        my_df[ my_row_filter, my_column_filter  ] = 6

        # (7)  With variables as np.array
        my_row_filter    = np.array([False, False, False, False, False, False, False, False, True, True])
        my_column_filter = np.array([True, False, False, False, False, True, False ])
        my_df[ my_row_filter, my_column_filter  ] = 7

        # Take a look inside
        print(my_df)
        print(my_df.print_all_data())
```

```python
```

```python
```

```python
```

```python
```

```python
```