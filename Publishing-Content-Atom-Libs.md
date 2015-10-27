This repo is capable of generating, from the same Thrift source, libraries for a number of different languages. These are therefore published using different mechanisms.

# JavaScript / Node

The JS version of the code is published to the npm public repository using the provided `package.json` file.

To publish, you should build the source code using SBT in the root project (which will cause Thrift to generate both Java and JavaScript code in the `generated/` folder).

You should then bump the version in the `package.json`.

To publish to npm you will need an account. Create one at http://npmjs.com and then login to that account with `npm login`.

At that point you should be able to run `npm publish` to publish to https://www.npmjs.com/package/guardian-contentatom.

See https://docs.npmjs.com/getting-started/publishing-npm-packages for more info.

# Java / Scala

The Java library is built using SBT in the root project and then publishing to the Maven repository using the normal process.

To build the scala library, enter the `scala` SBT project (`project scala`) and then use `+` in front of the normal building and publishing commands to make sure you cross compile the library for the different Scala versions.