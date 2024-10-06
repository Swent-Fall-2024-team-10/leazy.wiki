## Important
We should not use react-test-renderer or @types/react-test-renderer because it is deprecated, as mentioned here : 
- https://react.dev/warnings/react-test-renderer

As recommended by React-team, we should use : 
- [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/) 
- [@testing-library/react-native](https://callstack.github.io/react-native-testing-library/docs/start/intro)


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

The test directory should be \_\_tests\_\_, and the name of the test files should follow this format : <name_of_tested_component>-test.tsx
The example directory tree above gives an example of the file name format

## Running tests using jest 

You can execute your tests in the terminal by running the command :
```bash
$npm run test
```
This command not only runs the tests but also generates a code coverage report. Since Jest is configured to operate in --watchAll mode, it will automatically run all tests whenever changes are detected. This feature allows you to see test results in real-time, eliminating the need to manually rerun the command after each change.