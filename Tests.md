# What is a Unit Test?

A `unit test` is a type of test that is used to test a single unit of code, such as a function or a class. The purpose of a unit test is to verify that the unit of code behaves as expected under different conditions. Unit tests are typically written by the developer who wrote the code being tested, and they are used to ensure that the code is working correctly and to catch any bugs or errors that may be present in the code.

There is another type of test called `integration test`, which is used to test how different units of code work together. Integration tests are used to verify that the different units of code interact correctly with each other and that the system as a whole behaves as expected.

For the purpose of this project, **we will refer to both** unit tests and integration tests as `unit tests` for simplicity.

# How to write a Unit Test?

To write a unit test, you need to follow a well-defined process that includes the following steps:

## 1. **Identify the unit of code to be tested**

The first step in writing a unit test is to identify the unit of code that you want to test. This could be a function, a class, or a method, most of the time ot will be a functionality or an endpoint.

## 2. **Identify both the success and failure cases**

Once you have identified the unit of code to be tested, you need to identify both the success and failure cases for the unit of code. This will help you to determine what the expected behavior of the unit of code should be under different conditions. You can `write a list of test cases` that you want to test for both success and failure cases so you can have a clear idea of what you are testing later.

## 3. **Write the test code**

Once you have identified the unit of code to be tested and the test cases to be tested, you can write the test code. It should be written in a separate file from the code being tested, and it should be written in a way that is easy to read and understand. The project uses the Django testing framework, so you can use the `TestCase` class to write your test cases.

```python
from django.test import TestCase

class MyTestCase(TestCase):
    # Test cases go here
    def success_test(self):
        # Test code here
        self.assertEqual(1, 1)

    def failure_test(self):
        # Test code here, validate that the code fails accordingly
        self.assertNotEqual(1, 2)
```

- To test endpoints, you can use the `Client` class to make requests to the API and validate the response.

```python
from django.test import TestCase, Client

class MyTestCase(TestCase):
    def test_my_endpoint(self):
        client = Client()
        response = client.get('/my-endpoint/')
        self.assertEqual(response.status_code, 200)
```

:bangbang: **Important**: Naming conventions are important since:

When you run your tests, the default behavior of the test utility is to find all the test case classes (that is, subclasses of unittest.TestCase) in any `file whose name begins with test`, automatically build a test suite out of those test case classes, and run that suite. ([source](https://docs.djangoproject.com/en/5.1/topics/testing/overview/))

:exclamation: **Note**: If your module/app insn't big enough to have a `tests` package, you can just create a `tests.py` file alongside your `admin.py`, `models.py`, `views.py`, etc files.

## 4. **Run the test code**

Once you have written the test code, you can run the test code to see if it passes or fails. You can run the test code using the `python manage.py test` command, which will run all the test cases in the project.

- Linux/MacOS

```bash
python3 manage.py test
```

- Windows

```powershell
py manage.py test
```

- You can also run a specific subset of tests by specifying the app name, folder, filename, TestCase class, or test method. In the last case, you are only running a single test.

```bash
python3 manage.py test <appname>.<folder/s|optional>.<filename>.<TestCaseClass>.<test_method>
```

**Example:**

```bash
python3 manage.py test rental.tests.test_game.GameTests
```

This will run only the `GameTests` test case from the `test_game.py` file in the `tests` folder of the `rental` app.
