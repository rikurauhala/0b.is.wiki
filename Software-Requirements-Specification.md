# Software Requirements Specification

## Purpose

The purpose of the application is to provide a **simple**, **fast** and **easy-to-use** way for converting numbers to different formats, such as binary numbers to decimal numbers and vice versa. The intended audience consists of university students majoring in computer science or other technical fields and any others interested in number conversion. The application offers a way to just type the number and see the results immediately. All relevant functionality must be properly and thoroughly tested so the user can rely on the results being correct.

The *primary* objective is for the application to be **useful**. The *secondary* is for it to be **educational**.

## Open source

Source code is published with an open source license, [MIT](https://github.com/rikurauhala/0b.is/blob/main/LICENSE.md). Source code is hosted on GitHub and will always be open to issues and pull requests from anyone wishing to contribute to the project. The contributing rules should remain simple and keep the barrier of entry for new contributers as low as possible.

Extensive documentation is essential.

## Technology

The application is written in [TypeScript](https://www.typescriptlang.org) using the [React](https://reactjs.org) library. The application is deployed to [GitHub Pages](https://pages.github.com) and can be accessed via any modern web browser. All calculation can be done inside the application and no user data is stored so there is no need for a separate backend service. The application is a pure frontend application only.

Continuous integration is implemented with [GitHub Actions](https://github.com/features/actions). The CI pipeline runs [ESLint](https://eslint.org) to enforce code style rules. The pipeline also runs unit tests. Code coverage is monitored with codecov.io. All new features should pass the tests and be up to the standards enforced by the linter rules. Test coverage can be temporarily allowed to decline as new functionality is written.

## User interface

As a web application, the app can be accessed via any modern web browser. The user interface is built with [Material UI](https://mui.com). It should be simple and contain only relevant information with no distractions or unnecessary elements to keep the application informative and uncluttered. The application must before all be **simple**, **fast** and **easy-to-use**.

Simple means that there should be no irrelevant information cluttering the user interface. Fast means the code is optimized (by architectural decisions as well as optimization made by the TypeScript compiler). The results should be displayed without delay. Easy-to-use refers to how intuitive the application user interface is. Can the user know how to use the application without spending too much (or rather, any) time reading a manual.

The user interface is also *responsive*.

## Functionality

:white_check_mark: = implemented

### Primary

- Support for the following numeral systems:
  - Base-2 (binary) :white_check_mark:
  - Base-8 (octal) :white_check_mark:
  - Base-10 (decimal) :white_check_mark:
  - Base-16 (hexadecimal) :white_check_mark:

### Secondary

- Dark mode :white_check_mark:
- Information about numeral systems and their practical usage scenarios :white_check_mark:
- Support for fractions (Issue [#69](https://github.com/rikurauhala/0b.is/issues/69))
- Support for query params (Issue [#60](https://github.com/rikurauhala/0b.is/issues/60))
- Support for more systems:
  - Base-3
  - ...
  - Base-36
- UI available in different languages (Issue [#70](https://github.com/rikurauhala/0b.is/issues/70))
  - English :white_check_mark:
  - Finnish

Do you have an idea for new features? [Tell us](https://github.com/rikurauhala/0b.is/blob/main/CONTRIBUTING.md#suggesting-improvements) about it!
