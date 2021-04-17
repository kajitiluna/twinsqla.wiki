## Usage

### First step (In case that TWinSQLA object is available in global scope)

```python
from typing import Optional
from collections import OrderedDict
import sqlalchemy
from twinsqla import TWinSQLA

engine: sqlalchemy.engine.base.Engine = sqlalchemy.create_engine(...)
sqla: TWinSQLA = TWinSQLA(engine)

class StaffDao():
    @sqla.select("SELECT * FROM staff WHERE staff_id = /* :staff_id */1")
    def find_by_id(self, staff_id: int) -> Tuple[OrderDict, ...]:
        pass
```

At first, create instance of sqlalchemy engine, and create TWinSQLA instance with sqlalchemy engine.
```python
engine: sqlalchemy.engine.base.Engine = sqlalchemy.create_engine(...)
sqla: TWinSQLA = TWinSQLA(engine)
```

To execute select query, use `sqla.select` decorator. In this case, `sqla` is TWinSQLA instance.
```python
@sqla.select("SELECT * FROM staff WHERE staff_id = /* :staff_id */1")
def find_by_id(self, staff_id: int) -> Tuple[OrderDict, ...]:
    pass
```

The above example, select query in decorator's argument is written as "two-way SQL."
When called `dao.find_by_id(staff_id=10)`, then the like following code will be executed.
```python
> query = sqlalchemy.sql.text("SELECT * FROM staff WHERE staff_id = :staff_id")
> engine.execute(query, {staff_id:10})
```
The execution results will be converted to sequence of OrderedDict, and returned from the above method.

The `sqla.select` decorator can return object for your custom class, or return the results iterable.  For more details, see the other section.

### In production usage

For about production usage, you may separate source codes as dao classes, entity classes, and handling transaction classes.

```python
from dataclasses import dataclass, field
import twinsqla
from twinsqla import TWinSQLA, table, autopk

# Entity class
@dataclass(frozen=True)
@table("staff", pk=autopk("staff_id"))
class Staff:
    staff_id: int = field(default=None)
    staff_name: str = field(default=None)
    age: int = field(default=None)


# Dao class
class StaffDao:
    def __init__(self, sqla: TWinSQLA):
        self.sqla: TWinSQLA = sqla

    @twinsqla.select(
        "SELECT * FROM staff WHERE staff_id >= /* :more_than_id */2",
        result_type=List[Staff]
    )
    def fetch(self, more_than_id: int) -> List[Staff]:
        pass

    @twinsqla.insert()
    def insert(self, staff: Staff):
        pass


# Service class (Handling database transaction)
class StaffService:
    def __init__(self, sqla: TWinSQLA):
        self.sqla: TWinSQLA = sqla
        self.staff_dao: StaffDao = StaffDao(sqla)

    def find_staff(self, more_than_id: int) -> List[Staff]:
        return self.staff_dao.fetch(more_than_id)

    def register(self, staff_name: str, age: int):
        new_staff: Staff = Staff(staff_name=staff_name, age=age)

        # DB transaction scope
        with self.sqla.transaction():
            self.staff_dao.insert(new_staff)
```

#### Dao class

##### Initializing

In this cases, the TWinSQLA object is not existed in global scope but only in dao instance scope. So, you cannot use TWinSQLA instance decorators (for example : `@sqla.select()`) at the dao methods.
Instead of using instance decorators, you can use TWinSQLA function decorators. (for example : `@twinsqla.select()`)

When executing, the TWinSQLA function decorators search TWinSQLA object. By this search, TWinSQLA instance can be found specified by one of the follow ways.

- By configured with instance parameter with named 'sqla'. (above the sample code)
    ```python
    def __init__(self, sqla: TWinSQLA):
        self.sqla: TWinSQLA = sqla
    ```

- Or, the other way, by specified with method arguments with named 'sqla'.
    ```python
    @twinsqla.select(...)
    def fetch(self, sqla: TWinSQLA, more_than_id: int) -> List[Staff]:
        pass
    ```

##### Select

To executing select query, you need to use `twinsqla.select()` function decorator instead of `sqla.select()` instance decorator.
```python
@twinsqla.select(
    "SELECT * FROM staff WHERE staff_id >= /* :more_than_id */2", ...
)
def fetch(self, more_than_id: int) -> ... :
    pass
```

You can customise the results of select query by the decorator's argument `result_type`.
The argument `result_type` needs to be specified a class or sequence of a class.
In the case that results of select query is more than one object, you need specify the `result_type` as sequence of a class. (for example, `List[...]`)
```python
@twinsqla.select(
    ... , result_type=List[Staff]
)
def fetch(...) -> List[Staff]:
    pass
```
In the above code, each one result of select query is convert to Staff instance, and `fetch()` method returns list of Staff.

##### Insert

Other examples, to insert a record, you can use `twinsqla.insert()` function decorator.
```python
@twinsqla.insert()
def insert(self, staff: Staff):
    pass
```
The `insert()` decorator automatically build insert query with `Staff` instance which class decorated by `@table()` with table_name.
```python
> query = sqlalchemy.sql.text("INSERT INTO staff(staff_name, age) VALUES (:staff_name, :age)")
> engine.execute(query, {staff_name: staff.staff_name, age: staff.age})
```

By other way, you can build insert query by your hand as following.
```python
@twinsqla.insert("INSERT INTO staff(staff_name, age) VALUES (:staff_name, :age)")
def insert(self, staff_name: str, age: int):
    pass
```

#### Entity class

##### Result of select

Entity class of select query needs to have the constructor with arguments of listed column names
```python
class Staff:
    def __init__(self, staff_id: int, staff_name: str, age: int):
        self.staff_id: int = staff_id
        self.staff_name: str = staff_name
        self.age: int = age
```

The above code can be replaced to the following with decorated by `@dataclass()`.
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Staff:
    staff_id: int
    staff_name: str
    age: int
```

##### Insert

Entity class of insert query with automatically building needs to be decorated by `@table()` with argument of the table name and have attributes for inserting.

```python
@dataclass(frozen=True)
@table("staff", pk=autopk("staff_id"))
class Staff:
    staff_id: int = field(default=None)
    staff_name: str = field(default=None)
    age: int = field(default=None)
```

In the above code, use the `Staff` instance can insert into 'staff' table with columns 'staff_name' and 'age'. The column 'staff_id' is removed in insert query by specified `autopk('staff_id')` in `@table()`'s `pk` argument.

### Transaction
In using TWinSQLA, `TWinSQLA.transaction()` can handle database transaction by context manager via sqlalchemy api.
```python
with sqla.transaction():
    # execute query
```
When any exceptions are not occured in context block, then database transaction are commited. Otherwise, if any exceptions are occured, database transaction will be rollbacked and sqlalchemy exception are raised over context bock.

### Exceptions
In using TWinSQLA, two type base exceptions may be occured.
- `twinsqla.exceptions.TWinSQLAException`
- `sqlalchemy.exc.SQLAlchemyError`

`TWinSQLAException` is occured when your queries or implementation are invalid.
The other hand, `SQLAlchemyError` is raised by sqlalchemy.

In implementation, you need to consider about handling [sqlalchemy.exc.DBAPIError](https://docs.sqlalchemy.org/en/13/core/exceptions.html#sqlalchemy.exc.DBAPIError), which raised in database operation failed.
