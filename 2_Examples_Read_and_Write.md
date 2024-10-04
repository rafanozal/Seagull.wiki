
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

```python
   A    B    C          D   D  E   D
一  1  1.0  one 2001-01-20 NaT  0 NaT
二  0  0.0    0        NaT NaT  0 NaT
三  0  0.0    0        NaT NaT  0 NaT
四  0  0.0    0        NaT NaT  0 NaT
五  0  0.0    0        NaT NaT  0 NaT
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