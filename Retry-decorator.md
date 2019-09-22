```python
from essentials.decorators import retry


@retry()
def function_that_supports_automatic_retries():
    # do something...
    pass


@retry()
async def async_function_that_supports_automatic_retries():
    # do await something...
    pass
```

Options: in the example below, a function is retried up to 5 times, with a delay of 0.5 s between retries, and catching only a specific type of exception, for example `MyKindOfException`.

```python
from essentials.decorators import retry

# example: try again up to 5 times, with a delay of 0.5 s between retries,
@retry(times=5, delay=0.5, catch_exceptions_types=MyKindOfException)
def function_that_supports_automatic_retries():
    # do something...
    pass

```