Component is smallest piece of **mithril-node-components** projects. It follows [MVC] pattern with little bit enhancement for Mithril & ES6.
It has everything by itself. Logic, resource management and HTML‌ generate. You can use the components in any part of the project (or even in the other projects) without any special setup.

Each complement should inherit from components class and has three methods:

* controller
* view
* resources

controller
==========
It takes `params` as input and always return [Promise].

input
------
params has some default fields in:

* query params: All the query string parameters you have on URL request.
* static params: All the static params you created on `pages` variable on `app.js`.
* isMobile: True if the mobile browser detected as mobile device (By user-agent).

You can change `params generate` block on `app.js` to add whatever extra type of params you want to pass to your mithril components. If you design it right, you have these params in all of your mithril components in the project.

return
------
controller always return a [Promise]. If you load any asynchronous resources you can easily make it as [Promise], Ex:

```javascript
controller(params) {
    return new Promise((resolve, reject) => {
        http.get('http://SOME/REST/API', (res) => {
            let body = '';

            res.on('data', (chunk) => {
                body += chunk;
            });

            res.on('end', () => {
                resolve(JSON.parse(body));
            });

        }).on('error', function(e){
            reject(e);
        });
    });
}
```

If it's just some static data you can:

```javascript
controller(params) {
    return Promise.resolve({
        key: 'value'
    });
}
```

You can use [Promise methods] for more action on promises.

view
====
This method get **controller** as input (result of the controller Promise, not the Promise) and returns [mithril-node-render] object.

input
-----
The object controller return as promise result.

return
------
[mithril-node-render] which generate HTML with render.


resources
=========
Get result of controller promise (same as view) and return resource object array.

input
-----
The object controller return as promise result.

return
------
The resource object array. Resource object can have some fields in:

* title: Title you want to use for HTML page. Duplicate titles remove and the results concatenate and shows in page title. More than 60 characters for title will truncate.
* description: Description you want to use for HTML meta tag in page. Duplicate descriptions remove and the results concatenate and shows in page title. More than 160 characters for description will truncate.
* keywords: 
* script:
* script_src:
* css:
* css_src:

[MVC]: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller
[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Promise methods]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#Methods
[mithril-node-render]: https://github.com/StephanHoyer/mithril-node-render