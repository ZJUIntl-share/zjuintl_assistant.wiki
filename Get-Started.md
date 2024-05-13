## Get Started

There are 2 ways to install this module.

### Install from PyPI (Recommended)

```shell
pip install zjuintl-assistant
```

### Use as a git submodule

In your git repo, run

```shell
git submodule add https://github.com/ZJUIntl-share/zjuintl_assistant.git
```

## Examples

```python
from zjuintl_assistant import Assistant

assistant = Assistant(username='your_username', password='your_password')

# Get deadlines of assignments
deadlines = assistant.get_deadlines()
# Get 10 latest grades
grades = assistant.get_grades(10)
# Get 10 latest announcements (excluding ones without main content)
announcements = assistant.get_announcements(10)
# Get 10 latest announcements (including ones without main content)
announcements_full = assistant.get_announcements(10, full=True)
# Get 10 latest notices from myZJU (not fetching main content)
notices = assistant.get_notices(10)
# Get 10 latest notices from myZJU (English version and including main content)
notices_en_full = assistant.get_notices(10, EN=True, get_content=True)
```