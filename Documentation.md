This is the full documentation for the `clsproperties` library. Details on the usage and installation of the library will be documented here.

> [!NOTE]
> Skip to the relevant section:
> 
> - **[Installation](#Installation)**
> - **[Importation](#Importation)**
> - **[Classes](#Classes)**
> - **[Implementation](#Implementation)**

---

# clsproperties
- **Author:** [Isaac Bell](https://github.com/icb08)
- **Version:** [1.0.0](https://github.com/icb08/clsproperties/wiki/Changelog#1-0-0)

This library provides `classproperty` objects for controlled access to class attributes.

The `classproperty` class aims to emulate the behaviours of Python's built-in `property` class, providing controlled access to class attributes instead of instance attributes. Like `property` objects, `classproperty` objects support use both as a decorator and as a callable. Like `property` objects, `classproperty` objects are descriptors, supporting getter, setter and deleter functions.

## Links

- **[Source Code](https://github.com/icb08/clsproperties)**
- **[Issues](https://github.com/icb08/clsproperties/issues)**
- **[Documentation](https://github.com/icb08/clsproperties/wiki/Documentation)**
- **[Changelog](https://github.com/icb08/clsproperties/wiki/Changelog)**
- **[License](https://github.com/icb08/clsproperties/blob/main/LICENSE)**

---

# Installation

To use this library, it must first be installed.

> [!IMPORTANT]
> 
> ## Requirements
> 
> - **Python 3.6+**
> > To check your Python version, run the following command in the Python console:
> > 
> > <details open><summary>Windows</summary>
> > 
> > ```
> > py --version
> > ```
> > 
> > </details>
> > 
> > <details><summary>Unix / macOS</summary>
> > 
> > ```
> > python3 --version
> > ```
> > 
> > </details>
> > 
> > This library requires Python version 3.6 or later. If you have an older version of Python and want to update it, install a later version from https://python.org/

## Installing clsproperties

To install this library, run the following command in the Python console:

<details open><summary>Windows</summary>

```
py -m pip install clsproperties
```

</details>

<details><summary>Unix / macOS</summary>

```
python3 -m pip install clsproperties
```

</details>

## Updating clsproperties
If you have an older version of the library and want to update it, run the following command in the Python console:

<details open><summary>Windows</summary>

```
py -m pip install clsproperties --upgrade
```

</details>

<details><summary>Unix / macOS</summary>

```
python3 -m pip install clsproperties --upgrade
```

</details>

---

# Importation

To import this library, 