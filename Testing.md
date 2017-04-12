## Presentation 

As we are in web development world, there have plenty of libraries and framework that do nearly that do you want, but not exactly. Write unit tests during development is a very good practice but can become a nightmare into JavaScript world.
Based on [this question](http://stackoverflow.com/questions/2869827/how-to-test-chrome-extensions) on stackoverflow, I decided to use [sinon-chrome](https://github.com/acvetkov/sinon-chrome).
 
## Testing Framework
I decided to us Mocha as my testing framework because it seems to be the more used currently.
### [Mocha](http://mochajs.org/) 
>Mocha is a feature-rich JavaScript test framework running on Node.js and in the browser, making asynchronous testing simple and fun. Mocha tests run serially, allowing for flexible and accurate reporting, while mapping uncaught exceptions to the correct test cases. Hosted on GitHub.

**Mocha needs npm to be installed**
#### Mocha dependencies
##### NPM 
To install all dependencies before launching test, just run `npm install`. Npm will automatically check the dependencies of the application and install it for you.
**We need Node.js to use npm***

##### Node.js
> Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world.
#### Installing mocha
```
npm install --save-dev mocha
```
![mocha_install](img/mocha_install.PNG)

## Assertion Framework
As per testing framework, I decided to use the more trendy assertion framework, Chai.
### [Chai](http://chaijs.com/)
>Chai is a BDD / TDD assertion library for node and the browser that can be delightfully paired with any javascript testing framework.
* [API Documentation](http://chaijs.com/api/)

```
npm install mocha chai --save-dev
```
![chai_install](img/chai_install.PNG)

## Chrome mocks
In order to test chrome API out of the browser, we need a "mock" of it. 
### [Sinon-chrome](https://www.npmjs.com/package/sinon-chrome)
> Mocks for `chrome.*` extensions api via [sinon stubs](http://sinonjs.org/releases/v2.1.0/stubs/).
```shell
npm install sinon-chrome --save-dev
```
![sinon-chrome_install](img/sinon-chrome_install.PNG)

#### Documentation 
* Useful [link](http://legacy.sinonjs.org/docs/) to `calledOnce`, `calledTwice` and so on 

## Run test
Test script is set-up in `package.json` file.
By default, **mocha** looks for the glob `./test/*.js` and `./test/*.coffee`, so you may want to put your tests in `test/` folder.
```
  "scripts": {
    "test": "mocha"
  }
```
On root folder of the project, type command : 
```shell
npm test
```
## Run test with web-ext 
Following [this page](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Getting_started_with_web-ext), mozilla core developer are working on a tool to facilitate the build, test and release of web extension. Investigation should be done on this tool.
And complete test suite of the application will be launched.
This [issue](https://github.com/mozilla/web-ext/issues/497) is particularly helpful to understand unit test with web-extension 