# **Jest: A Guide**

Jest is a popular JavaScript testing framework that enables you to test JavaScript code in a convenient and easy way. It
is an open-source project created by Facebook and is often used in conjunction with React, but can be used with any
other JavaScript library or framework.

One of the key features of Jest is its ability to run tests in parallel, which makes it fast and efficient. It also has
a rich set of features such as built-in mocking, assertion testing, and code coverage reporting.

In this guide, we will go over how to set up Jest and use it to write and run tests for a JavaScript project.

## **Getting Started**

To use Jest, you need to have Node.js and npm installed on your system.

Once you have Node.js and npm installed, you can install Jest by running the following command:

```
npm install --save-dev jest
```

This command will install Jest as a development dependency in your project.

## **Writing Tests**

To write tests with Jest, you need to create a `__tests__` directory in your project and add test files to it. A test
file typically has a `.test.js` or `.spec.js` extension and contains one or more tests.

A test is a JavaScript function that takes in a `test` function from Jest as an argument. The `test` function is used to
define the behavior that the test should assert. Here is an example of a test:

```javascript
test('my test', () => {
    // test code goes here
});
```

Inside the test, you can write the code that should be executed and use Jest's built-in assertion functions to verify
that the expected behavior has been achieved. For example, the following test uses the `expect` function to assert that
a variable has a certain value:

```javascript
test('my test', () => {
    const value = 'hello';
    expect(value).toBe('hello');
});
```

Jest provides a rich set of assertion functions that you can use to test different aspects of your code. Some common
assertion functions are:

- **`expect(value).toBe(expectedValue)`**: Asserts that value is strictly equal to expectedValue.
- **`expect(value).toEqual(expectedValue)`**: Asserts that value is deeply equal to expectedValue.
- **`expect(value).toBeTruthy()`**: Asserts that value is truthy (i.e., it evaluates to true).
- **`expect(value).toBeFalsy()`**: Asserts that value is falsy (i.e., it evaluates to false).

To use these assertion functions, you need to import them from Jest. For example:

```javascript
import {
    expect,
    toBe,
    toEqual,
    toBeTruthy,
    toBeFalsy,

...
}
from
'jest';
```

You can also use Jest's `describe` function to group together related tests and provide a description for the group. For
example:

```javascript
describe('my tests', () => {
    test('first test', () => {
        // first test code goes here
    });

    test('second test', () => {
        // second test code goes here
    });
});
```

Using describe and test can help to organize your tests and make them easier to read and maintain.

### **Writing Asynchronous Tests**

Jest also provides a way to write asynchronous tests. To write asynchronous tests, you need to pass a callback function
to the test function. Jest will wait for the callback to be called before it considers the test to be complete. For
example:

```javascript
test('my test', (done) => {
    setTimeout(() => {
        // test code goes here
        done();
    }, 1000);
});
```

In the above example, Jest will wait for 1 second before it considers the test to be complete.

A more realistic example of an asynchronous test is one that makes an HTTP request to a server. For example:

```javascript
function fetchData(url) {
    return fetch(url).then(response => response.json());
}

it('fetches data from the API', async () => {
    const fakeData = {foo: 'bar'};
    const mockFetchPromise = Promise.resolve({
        json: () => Promise.resolve(fakeData),
    });
    jest.spyOn(global, 'fetch').mockImplementation(() => mockFetchPromise);

    const data = await fetchData('http://example.com/data');

    expect(data).toEqual(fakeData);
});
```

In this example, the `fetchData` function uses the `fetch` function to make an HTTP request to a remote API and return
the parsed JSON response.

The test uses Jest's `spyOn` function to mock the `fetch` function, returning a fake promise that resolves with a fake
JSON object. It then calls the `fetchData` function and uses Jest's `expect` function to verify that the returned data
is equal to the expected fake data.

To test an async function using Jest, you can use the `async` keyword in the test function and use the `await` keyword
to wait for the async function to complete. You can then use the `expect` function to make assertions on the returned
value.

Keep in mind that you will need to have a version of Jest that supports the `async`/`await` syntax in order to use this
approach. You can refer to the Jest documentation for more information on testing async code with Jest.

**Additional Notes**:
Async functions are generally used with mocking, a detailed guide on mocking can be found below in the `Mocking`
section.

## **Snapshot Testing**

Snapshot testing is a feature of Jest that enables you to write tests that assert the structure and content of React
components. With snapshot testing, you can capture the output of a React component as a "snapshot" and use that snapshot
to verify that the component has not changed.

When using snapshot testing, jest will create a `__snapshots__` directory in your project and add a snapshot file to it.
A snapshot file has the same name as the test file it belongs to and has a `.snap` extension. For example, if you have a
test file named `MyComponent.test.js`, jest would create a snapshot file named `MyComponent.test.js.snap`.

Here is an example of a snapshot test:

```javascript
import React from 'react';
import {render} from '@testing-library/react';

function MyComponent(props) {
    return <div>{props.message}</div>;
}

test('MyComponent renders correctly', () => {
    const {container} = render(<MyComponent message="Hello, world!"/>);
    expect(container).toMatchSnapshot();
});
```

In this example, the `container` object contains the rendered output of the `MyComponent` component.
The `toMatchSnapshot` function generates a snapshot of the `container` object and saves it to a `.snap` file. On
subsequent runs of the test, the snapshot will be compared to the current output of the test to ensure that the output
has not changed unexpectedly.

If you want to update the snapshot to reflect changes in the output of the test, you can use the `-u` flag when running
Jest. This will update the snapshot to match the current output of the test.

Snapshot testing is a powerful tool for writing and maintaining tests for React components. It can help to ensure that
your components are working as expected and reduce the amount of manual testing that you need to do.

## **Mocking**

Mocking is a technique for isolating the unit of code that you are testing by replacing external dependencies with "
mock" objects. This allows you to test the code in isolation and verify that it is working as expected without having to
worry about the behavior of the external dependencies.

Jest provides built-in support for mocking, which makes it easy to use in your tests. To create a mock object, you can
use Jest's `jest.fn()` function. This function creates a mock function that you can use in place of the real function in
your tests.

Here is an example of how to use `jest.fn()` to create a mock object:

```javascript
const mockFn = jest.fn();
```

Once you have created a mock function, you can use it to stub the behavior of the function that you are testing. For
example, you can use the `mockImplementation` method to specify the return value for the mock function:

```javascript
mockFn.mockImplementation(() => 'hello');
```

You can also use the `mockReturnValue` method to specify the return value for the mock function:

```javascript
mockFn.mockReturnValue('hello');
```

Once you have stubbed the behavior of the mock function, you can use it in your tests. For example, you can use
the `expect` function to verify that the mock function was called and that it returned the expected value:

```javascript
expect(mockFn).toHaveBeenCalled();
expect(mockFn()).toBe('hello');
```

Mocking is often used to test functions or components that make API requests, interact with a database, or perform other
types of I/O. By using mocks, you can test the component's behavior without actually making the API request or
interacting with the database, which can be faster and more reliable than making actual I/O calls.

Mocking can also be used to simulate error conditions or other unusual scenarios that might be difficult or impossible
to reproduce in a real environment. This can help you test how the component handles these scenarios and ensure that it
behaves correctly.

Some common examples of mocking include:

- **Mocking API requests**: You can use a mock function to simulate the behavior of an API request and verify that the
  component handles the response correctly.
- **Mocking database interactions**: You can use a mock function to simulate the behavior of a database query and verify
  that the component handles the response correctly.
- **Mocking timers**: You can use a mock function to simulate the behavior of a timer and verify that the component
  handles the timer correctly.

Mocking is a generally used with asynchronous functions, such as API requests and database queries. This is because the
behavior of asynchronous functions is often difficult to predict and can change depending on the environment in which
the code is running. By using mocks, you can ensure that the behavior of the asynchronous function is consistent and
predictable.

### Testing fetch requests

In this example, we will use a mock function to simulate the behavior of a fetch request and verify that the component
handles the response correctly.

This example can be used for both fetching data from an API and fetching data from a database.

Given the following function, which fetches data from an API:

```javascript
// my-module.js

export function fetchData(url) {
    return fetch(url).then(response => response.json());
}
```

The following tests written to test the `fetchData` function might look like this:

```javascript
// my-module.test.js

import {fetchData} from './my-module';

jest.mock('fetch');

it('fetches data from the API', async () => {
    const fakeData = {foo: 'bar'};
    const mockFetchPromise = Promise.resolve({
        json: () => Promise.resolve(fakeData),
    });
    global.fetch.mockImplementation(() => mockFetchPromise);

    const data = await fetchData('http://example.com/data');

    expect(data).toEqual(fakeData);
});
```

In this example, the `jest.mock` function is used to mock the `fetch` function in the `my-module` module. The test then
uses Jest's `mockImplementation` method to replace the `fetch` function with a mock that returns a fake promise that
resolves with a fake JSON object.

The `expect` function is then used to verify that the `fetchData` function returns the expected data in

```javascript
expect(data).toEqual(fakeData);
```

A powerful assertion you can add is:

```javascript
expect(global.fetch).toHaveBeenCalledWith('http://example.com/data');
```

This is an assertion that is used to verify that the `fetch` function was called with the expected arguments.

Lastly, if you are using Jest to mock the `fetch` function in your tests, it is generally a good idea to restore the
original `fetch` function after the test has completed. This can help prevent unexpected behavior in other tests that
might be affected by the mock.

To restore the original `fetch` function, you can use the `mockRestore` method on the mock function. For example:

```javascript
jest.spyOn(global, 'fetch').mockImplementation(() => mockFetchPromise);

// Run the test

global.fetch.mockRestore();

```

Keep in mind that you only need to call `mockRestore` on a mock function that you have previously set up
using `jest.spyOn`. If you did not set up the mock function using `jest.spyOn`, calling `mockRestore` will have no
effect.

It is generally a good practice to restore mocks after each test to ensure that the mocks do not affect other tests. You
can use the `afterEach` function from Jest to run cleanup code after each test. For example:

```javascript
afterEach(() => {
    global.fetch.mockRestore();
});
```

This will ensure that the `fetch` mock is restored after each test, regardless of whether the test passed or failed.

#### Additional Jest functions

Below are some additional Jest functions that can be use it in combination with other Jest mocking functions and
matchers to create more complex and expressive tests for your code.

##### toHaveBeenCalledWith

The `toHaveBeenCalledWith` function is a Jest matcher that checks whether the mock function was called with the expected
arguments. It returns `true` if the mock function was called with the specified arguments, and `false` if it was not.

In this case, the assertion is checking that the `fetch` function was called with the `'http://example.com/data'` URL.
If the `fetch` function was indeed called with this URL, the assertion will pass and the test will continue. If
the `fetch` function was called with a different URL or was not called at all, the assertion will fail and the test will
fail as well.

This assertion is useful for verifying that the component being tested is making the expected API call and passing the
correct arguments to the `fetch` function. It can help ensure that the component is functioning correctly and is not
making unexpected or incorrect API calls.

##### mockImplementationOnce

You can use the `mockImplementationOnce` method to specify the behavior of the mock function for a single call:

The `mockImplementationOnce` method is a Jest function that allows you to specify a one-time implementation for a mock
function. When the mock function is called, it will use the provided implementation for that call and then revert to the
original implementation for all subsequent calls.

For example, consider the following code:

```javascript
const mockFn = jest.fn();

mockFn.mockImplementationOnce(() => 'foo');
mockFn.mockImplementationOnce(() => 'bar');

console.log(mockFn()); // Outputs: 'foo'
console.log(mockFn()); // Outputs: 'bar'
console.log(mockFn()); // Outputs: undefined (original implementation)
```

In this example, the `mockFn` function is a mock function created using Jest's `fn` function.
The `mockImplementationOnce` method is then used to specify two different one-time implementations for the mock
function.

When the mock function is called the first time, it will use the first implementation (`'foo'`) and return that value.
When it is called the second time, it will use the second implementation (`'bar'`) and return that value. For all
subsequent calls, it will revert to the original implementation, which returns `undefined`.

The `mockImplementationOnce` method is useful for testing scenarios where a mock function needs to behave differently on
different calls.

## **Writing Tests for React**

While it is possible to test React components and hooks using Jest alone, the `@testing-library/react-hooks`
and `@testing-library/react` libraries provide additional utility functions and APIs that can make it easier to write
and maintain tests for React components and hooks.

For example, the `renderHook` function from `@testing-library/react-hooks` allows you to render a hook in a test
environment and get the hook's values and functions in a result object, making it easier to test the behavior of a
custom hook. The render function from `@testing-library/react` allows you to render a React component in a test
environment and get the rendered output in a container element, making it easier to test the rendering and behavior of a
component.

These libraries also provide functions for simulating DOM events, selecting elements in the rendered output, and waiting
for elements to appear or meet certain criteria, which can be useful when testing the interactions and asynchronous
behavior of React components and hooks.

By using these libraries with Jest, you can write more expressive and reliable tests for your React components and
hooks, and take advantage of the additional utility functions and APIs provided by these libraries.

I would be going through the process of using these libraries to write tests for a React component and a custom hook in
the next section.

### **Testing React Hooks**

The `@testing-library/react-hooks` library provides a collection of utility functions for testing React hooks. Some main
functions provided by this library are:

* `renderHook`: This function allows you to render a hook in a test environment and get the hook's values and functions
  in a result object. You can use this function to test the behavior of a custom hook.
* `act`: This function allows you to perform an action that will trigger a re-render of the hook. You can use this
  function to simulate events or interactions that would cause the hook to update its state.
* `waitForNextUpdate`: This function allows you to asynchronously wait for the hook to re-render after an action has
  been performed using act. You can use this function to test the asynchronous behavior of a hook.

To install this library, run the following command:

```
npm install --save-dev @testing-library/react-hooks
```

#### Testing a Custom Hook That Increments a Counter

Suppose you have a custom hook called `useCounter` that returns an object with a `count` and an `increment` function.
Here's an example of how you might test this hook using the `@testing-library/react-hooks` library:

```javascript
import {renderHook} from '@testing-library/react-hooks';

function useCounter() {
    const [count, setCount] = useState(0);
    const increment = () => setCount((prevCount) => prevCount + 1);
    return {count, increment};
}

it('increments the count', () => {
    const {result} = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
    act(() => {
        result.current.increment();
    });
    expect(result.current.count).toBe(1);
});
```

In this example, the test uses the renderHook function from `@testing-library/react-hooks` to render the useCounter
hook. It then uses the act function from @testing-library/react-hooks to simulate a call to the increment function, and
verifies that the hook's count value has been incremented to 1.

#### Testing a Custom Hook That Fetches Data

Suppose you have a custom hook called `useFetch` that fetches data from a remote API and returns the data as well as a
loading state and an error state. Here's an example of how you might test this hook using
the `@testing-library/react-hooks` library:

```javascript
import {useState, useEffect} from 'react';
import {act, renderHook} from '@testing-library/react-hooks';

function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        async function fetchData() {
            try {
                const response = await fetch(url);
                const data = await response.json();
                setData(data);
            } catch (error) {
                setError(error);
            } finally {
                setLoading(false);
            }
        }

        fetchData();
    }, [url]);

    return {data, loading, error};
}

it('fetches data from the API', async () => {
    const fakeData = {foo: 'bar'};
    const mockFetchPromise = Promise.resolve({
        json: () => Promise.resolve(fakeData),
    });
    jest.spyOn(global, 'fetch').mockImplementation(() => mockFetchPromise);

    const {result, waitForNextUpdate} = renderHook(() =>
        useFetch('http://example.com/data')
    );

    expect(result.current.loading).toBe(true);
    expect(result.current.error).toBe(null);
    expect(result.current.data).toBe(null);

    await waitForNextUpdate();

    expect(result.current.loading).toBe(false);
    expect(result.current.error).toBe(null);
    expect(result.current.data).toEqual(fakeData);
});
```

In this example, the test uses the `renderHook` function from `@testing-library/react-hooks` to render the `useFetch`
hook. It then mocks the fetch function using Jest to return a fake response with some data.

The test uses the `waitForNextUpdate` function from `@testing-library/react-hooks` to asynchronously wait for the hook
to finish fetching the data from the API, and then uses the `expect` function from Jest to verify that the hook's state
has been updated correctly with the data from the API.

**Additional Notes**:
You can refer above to the `Writing Asynchronous Tests` section's additional notes for more information on asynchronous
testing.
Async functions are generally used with mocking, a detailed guide on mocking can be found above in the `Mocking`
section.

do note that snapshot testing for hooks possible, however, whether to use snapshot testing for your React hooks is a
decision that depends on your specific testing needs and requirements. Here are a few things to consider when deciding
whether to use snapshot testing for your hooks:

* Snapshot testing can be a fast and reliable way to test the output of a hook, as it does not require you to manually
  write assertions for every possible output of the hook.
* Snapshot testing is particularly useful for testing complex or dynamic output, such as lists of items or large blocks
  of HTML.
* Snapshot testing can be less useful for testing simple or static output, as it may require more manual maintenance to
  update the snapshot whenever the hook's output changes.
* Snapshot testing can be more difficult to debug than traditional assertion-based testing, as it does not provide as
  much information about the specific cause of a test failure.

Overall, snapshot testing can be a useful tool for testing React hooks, but it may not be the best choice for every
situation. You should consider your specific testing needs and choose the testing approach that best fits your
requirements.

### **Testing React Components**

The `@testing-library/react` library provides a collection of utility functions for testing React components. Some main
functions provided by this library are:

* `render`: This function allows you to render a React component in a test environment and get the rendered output in a
  container element. You can use this function to test the behavior and rendering of a component.
* `fireEvent`: This function allows you to simulate DOM events on elements in the rendered output. You can use this
  function to test the component's handling of user events and interactions.
* `getBy*` and `queryBy*`: These functions allow you to select elements in the rendered output based on various
  criteria, such as their text content, label text, or test ID. You can use these functions to test the rendering and
  content of a component.
* `waitFor*`: These functions allow you to asynchronously wait for elements in the rendered output to appear or meet
  certain criteria. You can use these functions to test the asynchronous behavior of a component.

To install this library, run the following command:

```
npm install --save-dev @testing-library/react
```

#### Testing a Function Component That Renders a Form

Suppose you have a function component called `SignUpForm` that renders a form with input fields for a user's email and
password. Here's an example of how you might test this component using the `@testing-library/react` library:

```javascript
import {render, fireEvent} from '@testing-library/react';
import SignUpForm from './SignUpForm';

it('submits the form with the email and password', () => {
    const handleSubmit = jest.fn();
    const {getByLabelText, getByText} = render(
        <SignUpForm onSubmit={handleSubmit}/>
    );

    const emailInput = getByLabelText('Email');
    const passwordInput = getByLabelText('Password');
    const submitButton = getByText('Sign Up');

    fireEvent.change(emailInput, {target: {value: 'user@example.com'}});
    fireEvent.change(passwordInput, {target: {value: 'password'}});
    fireEvent.click(submitButton);

    expect(handleSubmit).toHaveBeenCalledWith({
        email: 'user@example.com',
        password: 'password',
    });
});
```

In this example, the test uses the `render` function from `@testing-library/react` to render the `SignUpForm` component
with a mock `onSubmit` prop. It then uses the `getByLabelText` and `getByText` functions to select the form's input
fields and submit button.

The test uses the `fireEvent` function to simulate changes to the input fields and a click on the submit button. It then
uses the `expect` function from Jest to verify that the `handleSubmit` mock function was called with the correct email
and password values.

This test checks that the `SignUpForm` component is correctly handling user input and calling the `onSubmit` prop when
the form is submitted.

#### Testing a Class Component That Renders a List of Items

Suppose you have a class component called `ItemList` that renders a list of items from an array of data. Here's an
example of how you might test this component using the `@testing-library/react` library:

```javascript
import {render, getAllByTestId} from '@testing-library/react';
import ItemList from './ItemList';

const items = [
    {id: 1, name: 'Item 1'},
    {id: 2, name: 'Item 2'},
    {id: 3, name: 'Item 3'},
];

it('renders a list of items', () => {
    const {container} = render(<ItemList items={items}/>);
    const itemElements = getAllByTestId(container, 'item');

    expect(itemElements).toHaveLength(items.length);
    items.forEach((item, index) => {
        expect(itemElements[index]).toHaveTextContent(item.name);
    });
});
```

In this example, the test uses the `render` function from `@testing-library/react` to render the `ItemList` component
with some fake data. It then uses the `getAllByTestId` function to find all elements in the rendered output with a test
ID of `item`.

The test uses the `expect` function from Jest to verify that the correct number of items were rendered, and that the
rendered items have the correct names. This test checks that the `ItemList` component is correctly rendering a list of
items based on the provided data.

**Additional Notes**:
Snapshot testing can be used here to verify that the rendered output of a component has not changed unexpectedly. You
can use the `@testing-library/react` library's `render` function to render a component and get the rendered output in a
container element, and then use the `container` element's `innerHTML` property to create a snapshot of the rendered
output.

```javascript
import {render} from '@testing-library/react';
import ItemList from './ItemList';

const items = [
    {id: 1, name: 'Item 1'},
    {id: 2, name: 'Item 2'},
    {id: 3, name: 'Item 3'},
];

it('renders a list of items', () => {
    const {container} = render(<ItemList items={items}/>);
    expect(container.innerHTML).toMatchSnapshot();
});
```

The example above uses the `render` function from `@testing-library/react` to render the `ItemList` component with some
fake data. It then uses the `expect` function from Jest to verify that the rendered output matches the snapshot. This
test checks that the `ItemList` component is correctly rendering a list of items based on the provided data.

For more information, you can refer to the `Snapshot Testing` section above.

## **Running Tests**

To run your tests with Jest, you can use the `jest` command-line interface (CLI). The `jest` command takes a number of
options that you can use to control how the tests are run. Here are some common options:

- `jest --watch`: Runs Jest in watch mode, which means that it will re-run the tests whenever a file is changed.
- `jest --coverage`: Generates code coverage reports for the tests.
- `jest --verbose`: Displays additional information about the tests that are being run.

You can also use the `jest` command to run a specific test file individually. For example, to run the tests
in `my-test.test.js`, you can run the following command:

```

jest -t 'my-test.test.js'

```

For a complete list of options, you can run `jest --help` to see all the available options.

A basic guide on implementing automatic testing can be found below in the `Best Practices` section.

## **Best Practices**

Here are some best practices for using Jest effectively:

- Keep your tests organized by using `describe` and `test` to group related tests together.
- Use `beforeAll` and `afterAll` to set up and tear down global state before and after running your tests.
- Use `beforeEach` and `afterEach` to set up and tear down local state before and after each test.
- Use snapshots to test the structure and content of your React components.
- Use mocking to isolate the unit of code that you are testing and stub the behavior of external dependencies.
- Use `jest.mock` to automatically mock dependencies when running your tests.
- Use `jest-extended` to add additional assertion functions to Jest.

Following these best practices can help to improve the reliability and maintainability of your tests.

One additional best practice to consider is to use continuous integration (CI) to automatically run your tests whenever
you push changes to your code repository. CI tools such as Travis CI, CircleCI, and Jenkins can be configured to run
your tests whenever you push a new commit to your repository. This can help to ensure that your code is always tested
and working as expected.

To use CI with Jest, you need to add a `jest` script to your `package.json` file and specify the options for running
your tests. For example:

```
{
  "scripts": {
    "jest": "jest --coverage --verbose"
  }
}
```

In this example, the `jest` script is configured to run Jest with the `--coverage` and `--verbose` options. This will
generate code coverage reports and display additional information about the tests that are being run.

Once you have added the `jest` script to your `package.json` file, you can configure your CI tool to run the script
whenever you push changes to your repository. The specific steps for configuring your CI tool will depend on which tool
you are using, but in general, you will need to add a configuration file to your repository (e.g., `.travis.yml` for
Travis CI) and specify the commands that should be run to test your code.

Using CI with Jest can help to automate the testing process and ensure that your code is always tested and working as
expected.

In summary, Jest is a powerful and feature-rich JavaScript testing framework that makes it easy to write and run tests
for your JavaScript code. By following the guidelines and best practices in this guide, you can use Jest effectively to
improve the reliability and maintainability of your code.

## **Setting Up the Test Environment**

Before you can run your tests, you need to set up the test environment by telling Jest where to find your test files and
how to transform the code in those files. You can do this by adding a jest property to your package.json file, like
this:

```
{
  "jest": {
    "testPathIgnorePatterns": [
      "/node_modules/",
      "__tests__/helpers"
    ],
    "transform": {
      "^.+\\.js$": "babel-jest"
    }
  }
}
```

The `testPathIgnorePatterns` property is an array of glob patterns that Jest uses to determine which files to ignore
when searching for tests. In the example above, the `/node_modules/` and `__tests__/helpers` patterns are used to
exclude the `node_modules` directory and the `__tests__/helpers` directory from the test search.

The `transform` property is an object that specifies how Jest should transform the code in your test files. In the
example above, the `babel-jest` package is used to transform JavaScript code using Babel.

## **Running Tests with the CLI**

Once you have set up the test environment, you can run your tests by using the jest command-line interface (CLI). To do
this, run the following command:

```
npx jest
```

This will run all the tests in your project and print the results to the console. By default, Jest will only run tests
that have changed since the last time you ran it, which can make running tests faster.

You can also run specific tests or test files by providing the path to the test or file as an argument to the `jest`
command. For example, to run all the tests in a file named `my-tests.test.js`, you can run the following command:

```
npx jest my-tests.test.js
```

To run a specific test within a file, you can provide the name of the test as an argument to the `jest` command. For
example, if you have a test named `myTest` in a file named `my-tests.test.js`, you can run it with the following
command:

```
npx jest my-tests.test.js -t myTest
```

## Conclusion

In this guide, we have covered the basics of using Jest to write and run tests for a JavaScript project. We have
discussed how to set up Jest, write tests, and run them using the CLI. We have also touched on some of Jest's advanced
features, such as snapshot testing and mocking.

With Jest, you can quickly and easily test your JavaScript code and ensure that it is working as expected. This can save
you time and effort in the long run, and help you build more robust and reliable applications.

