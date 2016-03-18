### Home page

This section of the app is based upon the following scripts/file/template : 

* [`client/templates/home.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/home.jade) that house the `jade` template.
* [`client/templates/home.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/home.js) that house the `js` code.

### Route conf

[`lib/router.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/lib/router.js#L9)

``` js
Router.route('/', {
	name: 'home'
});
```

name : It's the `jade` name of the template

