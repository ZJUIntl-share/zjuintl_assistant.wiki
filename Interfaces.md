# Interfaces

## Public Interfaces

### `Assistant` class

#### `__init__(self, username: str, password: str)`

Create an assistant instance.

- `username`: Your username.
- `password`: Your password.

#### `logout(self)`

Logout all sessions.

#### `login(self)`

Login using zjuam.

#### `login_blackboard(self)`

Login to blackboard.

#### `login_myZJU(self)`

Login to myZJU.

#### `get_due_assignments(self) -> list[data_classes.BB_DueAssignment]`

Get due assignments from blackboard.

Returns a list of `BB_DueAssignment` objects.

##### `BB_DueAssignment` class

- `course: str`: Course name.
- `title: str`: Assignment title.
- `date: datetime.datetime`: Due date.

#### `get_bb_grades(self, count: int) -> list[data_classes.BB_Grade]`

Get grades from blackboard.

##### `BB_Grade` class

- `course: str`: Course name.
- `title: str`: Grade title.
- `pointsPossible: float`: Points possible.
- `grade: float`: Grade.
- `date: datetime.datetime`: Date.

#### `get_bb_announcements(self, count: int, full: bool = False) -> list[data_classes.Announcement]`

Get announcements from blackboard.

##### `Announcement` class

- `title: str`: Announcement title.
- `course: str`: Course name.
- `html_content: str`: HTML content.
- `date: datetime.datetime`: Date.
- `event_type: str`: Event type.
- `get_event_message(self) -> str`: Get readable event message.

#### `get_myZJU_notices(self, count: int, EN: bool = False, get_content: bool = False) -> list[data_classes.MyZJU_Notice]`

Get notices from myZJU.

##### `MyZJU_Notice` class

- `title: str`: Notice title.
- `link: str`: Notice link.
- `content: str`: Notice content.
- `date: datetime.datetime`: Date.

#### `get_cookie_jar(self, key: str = None, base: str = None) -> requests.cookies.RequestsCookieJar`

Get cookie jar.

- `key`: Key for the cookie jar. If `None` or not provided, the name of the caller function will be used as the key.
- `base`: If provided, the new cookie jar will be copied from the cookie jar with the key `base`.
