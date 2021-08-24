# Python Tests

Python is a great scripting language with a vast set of modules. This is why we decided to test the shell with ptyhon.

We created the file *./test_runner.py* with a set of routines for easily running automated tests.

## Test Routines

### Routine 1

```python
betty_checks()
```

This function checks for **Betty** errors and only prints output that shows an error or warning in your code files.

### Routine 2

```python
check_function_usage(func_name)
```

This function checks for the presence of a function name (**func_name**) in your code files. It really isn't much better than a regex-powered full-text search on all *.c and *.h files in your code base. **func_name** has to be given as a string to your program. Strings in Python can be enclosed in either single or double quotes since it is not a statically-typed language.

### Routine 3

```python
ctrl_c_test()
```

We couldn't easily or didn't have enough time to implement a complex test for a program that receives **Ctrl+C** signals so we only run **Ctrl+C** checks once. Running this function would check if your program quits when a **SIGINT** or **Ctrl+C** signal is sent to your program.

### Routine 4

```python
run_tests(test_cases, show_output, test_type)
```

`test_type` is an Enum that could be one of the following values:

```python
Check_Types.Equality
Check_Types.Comparison
Check_Types.Manual
```

The default value is `Check_Types.Equality`.

`show_output` is a Boolean that could be either `True` or `False`.
If `show_output` is `True`, output is shown even for checks that passed. Output is always shown for failed checks. The default value is `False`.

`test_cases` is a list of Tuples with at least one item. The first item in the tuple is always a string, which represents the command to be executed. The string can end with either a newline or not.

```python
test_cases = [
  ('command_string'),
]
```

When `test_type == Check_Types.Equality`, only the first item in each tuple is needed. The command is run on the shell program as well as the base shell (the shell whose output we're trying to match).

When `test_type == Check_Types.Comparison`, the number of items in each tuple should be `3`. The first item would be the command string to be tested, the second item is the expected output, and the third item is the expected exit code. When this option is provided, the base shell program isn't run and the output of the shell program is compared against the second item in the current test case's tuple.

When `test_type == Check_Types.Manual`, only the output from the shell program being tested is produced. For this check type, the output is always shown.
