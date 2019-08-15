# Style Guide
This style guide will show you how to contribute with this repository. You must follow this guide if you want your test proposals will be added here. 

## File naming
Files must be named with the following structure:

`<task>-<title>.md`

Where:
1. `<task>` is the number of the task in the Holberton's project. You should use 2 digits (if your task are in the range 0 to 9 please add a padding zero).
2. `<title>` is the title you just wrote inside the markdown file (the title of the test).

## File saving
You must save your markdown file into the folder who has the number of the corresponding task.

## File formatting
Your markdown file should have the structure showed in [this template](https://github.com/dario-castano/shell-tester/blob/master/template.md). You should download and replace that with the information you want to add.

You can see an example [here](https://github.com/dario-castano/shell-tester/blob/master/example.md).

## Description of the markdown file
1. **Title:** The title of the test
2. **Goal:** The thing you want to achieve with the function or command
3. **Usage:** How should i write the command (The syntax)
4. **Notes:** What should be taking in account when we are using this function
5. **Expected return:** If this function or command should return something, write the value here, otherwise write `void`
6. **Expected output:** If this function or command should show any output explain here, otherwise write None
7. **Example:** Add a code snippet with at least one example
8. **In this case, simple shell should be:** If your own shell should success running the function or command you should write `success`, otherwise write `fail`.
9. **In this case, bin/sh should be:** If the default shell (usually bash) should success running the function or command you should write `success`, otherwise write `fail`.