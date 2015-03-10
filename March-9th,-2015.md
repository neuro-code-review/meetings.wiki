Maxwell presented Python code for running graph community analysis on fMRI data.

Some issues/ideas that were brought up:

- When working with [NiBabel](http://nipy.org/nibabel/), keep in mind that `get_data()` will load data as `int16` unless there is a scaling factor in the NIfTI header. As such, it's good to get in the habit of adding `.astype('float64')` (or `float32` if memory usage is a concern). This will help avoid things like arithmetic overflows.

- Docstrings should follow the [NumPy/SciPy conventions](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) as much as possible.

- The [`glob` module](https://docs.python.org/2/library/glob.html) is very useful when working with unix file paths.

- Using a [linter](http://en.wikipedia.org/wiki/Lint_%28software%29) plugin can help you catch errors as you code. Chris suggested [Pyflakes](https://github.com/pyflakes/pyflakes/), which is available as a plugin for most editors.

- Here's a guide to ["Transforming Code into Beautiful, Idiomatic Python"](https://gist.github.com/JeffPaine/6213790)

- Be mindful of [changes coming in Python 3](http://nbviewer.ipython.org/github/rasbt/python_reference/blob/master/tutorials/key_differences_between_python_2_and_3.ipynb).

- Values that do not change (constants) should be defined at the top of your code and be written in `ALL_CAPS`. Where possible, include a comment explaining what these values are and where they come from.
```
# Frequencies contributing to functional connectivity
# (Cordes et. al. 2001, ANJR)
BANDPASS = (0.01, 0.1)
```

- When naming iteration variables, `i` should only be used when the object is an index, and even then, a name like `i_scan` can often be more informative.

- In Python, [`is` and `==` are not interchangeable](http://stackoverflow.com/a/1504742).

- [Using `continue`](http://stackoverflow.com/a/8421045) can help avoid deeply nested loops that make code difficult to read.