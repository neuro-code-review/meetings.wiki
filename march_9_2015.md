Maxwell presented Python code for running graph community analysis on fMRI data.

Some issues/ideas that were brought up:

- When working with [NiBabel](http://nipy.org/nibabel/), keep in mind that `get_data()` will load data as `int16` unless there is a scaling factor in the NIfTI header. As such, it's good to get in the habit of adding `.astype('float64')` (or `float32` if memory usage is a concern). This will help avoid things like arithmetic overflows.

- Docstrings should follow the [NumPy/SciPy conventions](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) as much as possible.

- The [`glob` module](https://docs.python.org/2/library/glob.html) is very useful when working with unix file paths.

- Using a [linter](http://en.wikipedia.org/wiki/Lint_%28software%29) plugin can help you catch errors as you code. Chris suggested [Pyflakes](https://github.com/pyflakes/pyflakes/), which is available as a plugin for most editors.

- Here's a guide to ["Transforming Code into Beautiful, Idiomatic Python"](https://gist.github.com/JeffPaine/6213790)