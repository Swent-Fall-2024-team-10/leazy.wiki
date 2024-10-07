## Important
We should not use react-test-renderer or @types/react-test-renderer because it is deprecated, as mentioned here : 
- https://react.dev/warnings/react-test-renderer

As recommended by React-team, we should use : 
- [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/) 
- [@testing-library/react-native](https://callstack.github.io/react-native-testing-library/docs/start/intro)

If at some points test examples that you would like to reproduce use one of the deprecated libraries you will have to make some changes by "renderer" calls to a call `render` from the `'@testing-library/react-native'` library

let's take this example from jest : 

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

## Running tests using jest 

You can execute your tests in the terminal by running the command :
```bash
$npm run test
```
This command not only runs the tests but also generates a code coverage report. Since Jest is configured to operate in --watchAll mode, it will automatically run all tests whenever changes are detected. This feature allows you to see test results in real-time, eliminating the need to manually rerun the command after each change.