# Python Tests

Python is a great scripting language with a vast set of modules. This is why we decided to test the shell with ptyhon.

We created the file *./test_runner.py* with a set of routines for easily running automated tests.

## Test Routines

```python
betty_checks()
```

This function checks for **Betty** errors and only prints output that shows an error or warning in your code files.

```python
check_function_usage(func_name)
```

This function checks for the presence of a function name (**func_name**) in your code files. It really isn't much better than a regex-powered full-text search on all *.c and *.h files in your code base. **func_name** has to be given as a string to your program. Strings in Python can be enclosed in either single or double quotes since it is not a statically-typed language.

```python
ctrl_c_test()
```

We couldn't easily or didn't have enough time to implement a complex test for a program that receives **Ctrl+C** signals so we only run **Ctrl+C** checks once. Running this function would check if your program quits when a **SIGINT** or **Ctrl+C** signal is sent to your program.


