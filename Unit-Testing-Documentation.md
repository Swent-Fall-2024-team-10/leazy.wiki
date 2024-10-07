## Important
We should not use react-test-renderer or @types/react-test-renderer because it is deprecated, as mentioned here : 
- https://react.dev/warnings/react-test-renderer

As recommended by React-team, we should use : 
- [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/) 
- [@testing-library/react-native](https://callstack.github.io/react-native-testing-library/docs/start/intro)

If at some points test examples that you would like to reproduce use one of the deprecated libraries you will have to make some changes by "renderer" calls to a call `render` from the `'@testing-library/react-native'` library

let's take this example from jest which use a deprecated library and fix it: 

```Typescript
import React from 'react';
import renderer from 'react-test-renderer';
import Intro from '../Intro';

test('renders correctly', () => {
// They use renderer.create !! We can't do that because we don't use this library
  const tree = renderer.create(<Intro />).toJSON();
  expect(tree).toMatchSnapshot();
});
```
Instead you should write :

```Typescript
import React from 'react';
// Change the import 
import { render } from '@testing-library/react-native';
import Intro from '../Intro';

test('renders correctly', () => {
//  renderer.create to render() 
  const tree = render(<Intro />).toJSON();
  expect(tree).toMatchSnapshot();
});
```
And you should have a test that now run using the testing library of react-native instead of a deprecated one
You can find this example in the test_example folder

## File organization

The organization of the files for the unit testing should be similar to the bellow example : 

```
project-root/
├── components/
│   ├── ThemedText.tsx
│   └── __tests__/
│       └── ThemedText-test.tsx
└── utils/
    ├── index.tsx
    └── __tests__/
        └── index-test.tsx
```
## Naming the files 

The test directory should be \_\_tests\_\_, and the name of the test files should follow this format : <name_of_tested_element>-test.tsx
The example directory tree above gives an example of the file name format

## Writing basic unit tests

For this example we'll use a very basic component that has no props and we'll show the basic syntax of the testing library: 

```Typescript
import React from 'react'
import {Text, View} from 'react-native';

export default function UnitExample() {
    return (
        <View>
            <Text> Hello Adrien! </Text>
        </View>
    )
}
```
Now to write the test, can choose between two different ways of writing : 

if we want to create only a single test we could write : 
```Typescript
test('Unit test basic example', 
    () => {
        // We use the render function in order to render the tested component
        // and use the getByText function to get the text of the component
        const { getByText } = render(<UnitExample />);
        // Here we check if the text of the component is the one we expect
        // The getByText function is such that first we need to initialize it
        // with the render function, the value of getByText is the text of the component
        // Then here by passing the text we expect, we check if the text of the component
        // is the one we expect and using the toBeTruthy function we check the result of 
        // getByText function which will return true if the text it has is the one we expect
        expect(getByText('Hello Adrien!') ).toBeTruthy();
    })
```

But since we might have more complicated components, we might want to group tests using `describe()` function from Jest :

```Typescript
describe('Unit test suite', () => {
    //Here we would have put all the tests we want to run in the suite
    test('Unit test basic example', () => {
        const { getByText } = render(<UnitExample />);
        expect(getByText('Hello Adrien!') ).toBeTruthy();
    })

    test('Unit test basic example 2', () => {
        const { getByText } = render(<UnitExample />);
        expect(getByText('Hello Adrien!') ).toBeTruthy();
    })

    // We could have added more tests in the suite if we wanted to
})
//Note that these two tests are the same, it is just an example of how to write tests suite
```


## Testing components with props
Since the components will often have props, here's how we can test those type of components : 

## Testing functions and state changes


## Snapshot testing


## Running tests using jest 

You can execute your tests in the terminal by running the command :
```bash
$npm run test
```
This command not only runs the tests but also generates a code coverage report. Since Jest is configured to operate in --watchAll mode, it will automatically run all tests whenever changes are detected. This feature allows you to see test results in real-time, eliminating the need to manually rerun the command after each change.