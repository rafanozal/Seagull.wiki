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

### 2.- Creating a Seagull object with given dimensions

A Seagull object can also be initialized with a given dimension, such as this:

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

```python
```

The data frame is currently in this state:

Seagull works with Pandas as the underlying data handling. As such, a Seagull object can be created from either a Panda Data Frame or Panda Series