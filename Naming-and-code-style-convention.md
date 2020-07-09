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

Maximum Line Length: 120

Documentation: "[pydocstyle](https://pypi.org/project/pydocstyle/)" package

Type Hints: [PEP 484](https://www.python.org/dev/peps/pep-0484/)

"init" for classes must contain instances of components

Page class template:
`class NamePage: def __init__(self, driver): self._driver = driver self.name"component" = _instance of the component class_ _web elements which used in several methods_`

![a](https://i.paste.pics/0b025b75c388753b32cdb4a1734ab943.png?trs=6b38c975218c5fbdb15e276091c5a9e3131aa15a61fde3867f81ea2458f768f3)

# Documentation
* Outer Quotes: 'single'
* Inner Quotes: "double"

_'string "string" string'_