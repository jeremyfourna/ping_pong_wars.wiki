# Home page

This section of the app is based upon the following scripts/file/template : 

We use [jade](http://jade-lang.com/) for the html template.

[`client/templates/home.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/home.jade)

[`client/templates/home.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/home.js)

## Route conf

We use [iron router](http://iron-meteor.github.io/iron-router) for the routing.

[`lib/router.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/lib/router.js)

``` js
Router.route('/', {
	name: 'home',
	fastRender: true
});
```

name : It's the jade name of the template

