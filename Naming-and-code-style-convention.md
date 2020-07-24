# Naming

* page modules: `[title]`_page.py
* test modules: test_ftc_`[title]`_page.py

**Branches:** `[jira id]-[shorttitle]` or `[jira id]-[short-title]`

_dpoc-217-basepage_, _dpoc-217-base-page_

**Pages Class Title:** `[Title]`"Page"

_BasePage_

**Locators:** `"Locator"[LocatorTitle]` or `"Locators"[LocatorsTitle]`

_LocatorYourStoreLink_

_LocatorsShoppingCartButton_

**Components:** `[ComponentName]"Component"`

_SearchAreaComponent_

# Code style
Common: [PEP 8](https://www.python.org/dev/peps/pep-0008/)

PyPI packages for code/documentation style:
* [flake8](https://pypi.org/project/flake8/)
* [pylint](https://pypi.org/project/pylint/)
* [pydocstyle](https://pypi.org/project/pydocstyle/)

Maximum Line Length: 120

Type Hints: [PEP 484](https://www.python.org/dev/peps/pep-0484/)

```python
# Page class template

class NamePage:
    def __init__(self, driver: Remote) -> None:
        self._driver = driver
        self.name"component" = [instance of the component class]
        [web elements which used in several methods]
```

One style for locators (import By and create tuple with (By.`[selector type]`, '`location`'))
```python3
NAVBAR = (By.CLASS_NAME, 'list-inline')
```
Sort locators in a class by priority: 
* id;
* name; 
* class name;
* which path is shorter: XPath or CSS.

Page methods return None or new page instance.
Component methods should not return page classes.

# Documentation
* Outer Quotes: 'single'
* Inner Quotes: "double"

_'string "string" string'_
