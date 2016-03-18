### New Championship page

This sub section of the app is based upon the following scripts/file/template :

* [`client/templates/components/championships/createChampionship/createChampionship.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/createChampionship/createChampionship.jade)
 * That house the `jade` template used to create a new championship.
* [`client/templates/components/championships/createChampionship/createChampionship.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/createChampionship/createChampionship.js)
 * That house the `js` code used to create a new championship.
 * The component use the [`createChampionship`](https://github.com/dexterneo/ping_pong_wars/wiki/createChampionship-Method) method to add a new championship in the database.

### Routing

[`lib/router.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/lib/router.js#L14)

``` js
Router.route('/championship/new', {
	name: 'createChampionship'
});
```

`name` : It's the `jade` name of the template