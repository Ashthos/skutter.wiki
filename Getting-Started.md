> **TL; DR** There is an example project included with the Skutter source. That'll get your first test up and running

# 1. NPM

> npm install --save-dev skutter

# 2. Project Structure

Setup your project directory structure similar to the following:

    <Your Project Directory>
    |- src <your project source>
    |- test
        |- unit <your unit tests>
        |- bdd
            |- features 
            |- pages 
            |- steps

## Features

The features directory is where your 'test scripts' will live. In the Gherkin world, these are called _Features_.

## Pages

The pages directory is where you define the structure of the pages being tested. 

## Steps (Optional)

The steps directory is where you put your custom steps. This is optional as you may be able to do all your testing with the steps provided by Skutter.

# 3. Files

> Some of the code examples use [Lazy.js](http://danieltao.com/lazy.js/docs/#Lazy), you don't have to use Lazy.js, but we like it and so we do.

> You'll find a mixture of .ts and .js files listed below. We find typescript really good for large application development and would recommend it to others doing the same. If you haven't investigated typescript yet, we have provided a vanilla es6|ecmascript 2016 version in the examples as well.

The minimal set of files required to run a Skutter test is as follows:

    test/bbd/
          |-- features
          |      |- some.feature
          |-- pages
          |      |- pages.ts
          |      |- somePage.ts
          |-- protractor.config.js
          |-- skutter.config.js
          |-- run.js

## features/*.feature files

The **.feature** files contain the Gherkin Scenarios to run. Skutter will (recursively) find all the .feature files within the feature directory. 

For more information on Feature files, See the [Yadda Feature Specifications](https://github.com/acuminous/yadda-user-guide/tree/master/en/feature-specs). Skutter utilises [Yadda](https://github.com/acuminous/yadda) in its vanilla form, and so anything you can do in Yadda, you can do in Skutter.

If no _.feature_ files exist in this directory, Skutter will terminate and not do anything.

## pages/pages.ts

> Although not strictly absolutely necessary for Skutter to work, using a pages.js will encourage you to layout your files in a structured manner and helps maintainability.

    import * as Lazy from "lazy.js";

    import { Page } from "skutter";

    class Pages {

        private _pages: Page[] = [];

        constructor() {
            this._pages.push(require("./somePage.js"));
        }

        find(pageName: string): Page {
            let page = Lazy(this._pages).find(function (item){
                return item.name === pageName;
            });

            if (page === undefined || page === null) {
                throw new Error(`Unable to find a page with the name "${pageName}".`);
            }

            return page;
        }

    }

    export { Pages };

## pages/somePage.ts

> somePage is just an example name we have given this page. You will end up using more informative names such as 'homepage' or 'login' in your tests.

The page structure will be tailored for each page you are testing, therefore a boiler plate is not provided here. Check out the [[page structure specification|page-structure-specification]] to find out more.

## protractor.config.js

See the example [protractor.config.js](https://github.com/Ashthos/skutter/blob/master/example/protractor.config.js) file. A full reference is provided by the [protractor team](https://github.com/angular/protractor/blob/master/docs/referenceConf.js) which details all the options available to you.

## skutter.config.js

See the example [skutter.config.js](https://github.com/Ashthos/skutter/blob/master/example/skutter.config.js) file and the [[skutter.config.js|skutter-config-specification]] specification.

## run.js

    "use strict";

    var Skutter = require("skutter");
    Skutter.run();

# 4. Running your Tests

Execute the tests from the directory containing _skutter.config.js_ by using the following command

> node run

Where 'run' matches the name of your script file with the `Skutter.run();` code in it.