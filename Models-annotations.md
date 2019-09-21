`essentials` includes an implementation of models annotations, using `descriptors` to validate business objects in a consistent way. It is elaborated from a technique described in the book `Fluent Python` by [Luciano Ramalho](https://www.oreilly.com/people/27c09-luciano-ramalho), with an interesting addition: automatic generation of constructors (`__init__` methods) for classes that don't define one, but have model annotations.
It uses "Template Method" design pattern and metaprogramming.

## Example

```python
from essentials.models import Model, String, Guid, Date

class Person(Model):
    id = Guid(nullable=False)
    first_name = String(nullable=False)
    last_name = String(nullable=False)
    birth_date = Date(nullable=False)

# valid object:
person = Person('0fb59f3e-fb5a-404f-9798-afcc4e07fb82', 'Roberto', 'Prevato', '1986-05-30')

# raises exception:
person = Person('not-a-uuid', 'Jan', 'Kowalski', 'not-a-date')
```

## Automatic generation of &#95;&#95;init&#95;&#95;
Given a model defined like in this example:
```python
from essentials.models import Model, String, Int

class Address(Model):
    city = String(allow_blank=False)
    street = String(allow_blank=False)
    zip_code = String(pattern='^\\d{2}-\\d{3}$')
    house_number = Int()
    apartment_number = Int()
```
such class obtains at definition time (only once at runtime), a dynamically generated `__init__` method like this:

```python
def __init__(self,
             city,
             street,
             zip_code,
             house_number,
             apartment_number):
    self.city = city
    self.street = street
    self.zip_code = zip_code
    self.house_number = house_number
    self.apartment_number = apartment_number
```
If `__debug__` is True, generated code is saved inside a folder `built`, in files, which enables debugging. Otherwise, the code is evaluated in memory. This feature is implemented using `exec`.

If an `__init__` method is defined in the class or any parent, this generation doesn't happen. This feature can be disabled and **must** be disabled if classes are defined from users' input.

To disable, configure this environmental variable:
```bash
essentialsDISABLEEXEC=1
```
