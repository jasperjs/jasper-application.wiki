When you create jasper application by running `yo jasper:<APP-NAME>` generator also setup a testing enviroument for your application.

All tests places in `test` folder of your application. 

To run tests uses Karma test ruuner and jasmine. All tests in *.js files in `test` folder will be runned by karma. 

To run all tests type

``` shell
grunt test
```

By default tests runs in `PhantomJS` browser. You can setup karma to run tests in different browsers. See [karma docs](http://karma-runner.github.io/0.8/config/browsers.html) how to do that.

Test example:

``` typescript
module spa.tests {
    describe('Home page', () => {

        it('should has "home-page" title', () => {
            var page = new main.pages.HomePage();
            expect(page.name).toEqual('home-page');
        });

    });
}
```