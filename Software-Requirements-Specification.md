# Software Requirements Specification

## Purpose

The purpose of the application is to provide a **simple**, **fast** and **easy-to-use** way for converting numbers to different formats, such as binary numbers to decimal numbers and vice versa. Other number formats will be supported as well. The intended audience consists of university students majoring in computer science or other technical fields and any others interested in number conversion. The application offers a way to just type the number and see the results immediately. All functionality must be properly and thoroughly tested so the user can rely on the results being correct.

Source code is published with an open source license (MIT). Source code is hosted on GitHub and will always be open to issues and pull requests from anyone wishing to contribute to the project. The contributing rules should remain simple and keep the barrier of entry for new contributers as low as possible.

## Technology

The application is written in [TypeScript](https://www.typescriptlang.org) using the [React](https://reactjs.org) library. The application is deployed to [GitHub Pages](https://pages.github.com) and can be accessed via any modern web browser. All calculation can be done inside the application and no user data is stored so there is no need for a separate backend service. So by nature the application is a pure frontend application only.

Continuous integration is implemented with [GitHub Actions](https://github.com/features/actions). The CI pipeline runs [ESLint](https://eslint.org) to enforce code style rules. The pipeline also runs unit tests. Code coverage is monitored with codecov.io. All new features should pass the tests and be up to the standards enforced by the linter rules. Test coverage can be temporarily allowed to decline as new functionality is written.

## User interface

As a web application, the app can be accessed via any modern web browser. The user interface is built with [Material UI](https://mui.com). It should be simple and contain only relevant information with no distractions or unnecessary elements to keep the application informative and uncluttered. The application must before all be **simple**, **fast** and **easy-to-use**.

Simple means that there should be no irrelevant information cluttering the user interface. Fast means the code is optimized (by architectural decisions as well as optimization made by the TypeScript compiler). The results should be displayed without delay. Easy-to-use refers to how intuitive the application user interface is. Can the user know how to use the application without spending too much (or rather, any) time reading a manual.

## Functionality

### Primary

- The application will support at least the following number types:
  - Decimal
  - Binary
  - Hexadecimal

### Secondary

Secondary functionality could be implemented at a later date.
