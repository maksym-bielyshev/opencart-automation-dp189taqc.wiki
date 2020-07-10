# Naming

**Branches:** `[jira id]-[shorttitle]`

_dpoc-217-basepage_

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
* [flake8](https://www.python.org/dev/peps/pep-0008/)
* [pylint](https://pypi.org/project/pylint/)
* [pydocstyle](https://pypi.org/project/pydocstyle/)

Maximum Line Length: 120

Type Hints: [PEP 484](https://www.python.org/dev/peps/pep-0484/)

![a](https://i.paste.pics/0b025b75c388753b32cdb4a1734ab943.png?trs=6b38c975218c5fbdb15e276091c5a9e3131aa15a61fde3867f81ea2458f768f3)

One style for locators (import By and create tuple with (By.`[selector type]`, '`location`'))

_NAVBAR = (By.CLASS_NAME, 'list-inline')_

Sort locators by priority: id, name, class name, short XPath, css, long xpath.

Methods return None or new page instance.

# Documentation
* Outer Quotes: 'single'
* Inner Quotes: "double"

_'string "string" string'_