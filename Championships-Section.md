### Championships page

This section of the app is based upon the following scripts/file/template :

* [`client/templates/components/championships/championshipsWrapper.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/championshipsWrapper.jade)
 * That calls the `ChampionshipsComponent` component.
 * This file is only needed for the routing.
* [`client/templates/components/championships/championships.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/championships.jade)
 * That house the `jade` template for the `ChampionshipsComponent` component.
* [`client/templates/components/championships/championships.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/championships.js)
 * That house the `js` for the `ChampionshipsComponent` component.

#### Create a new championship page

This sub section of the app is based upon the following scripts/file/template :

* [`client/templates/components/championships/createChampionship/createChampionship.jade`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/createChampionship/createChampionship.jade)
 * That house the `jade` template used to create a new championship.
* [`client/templates/components/championships/createChampionship/createChampionship.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/client/templates/components/championships/createChampionship/createChampionship.js)
 * That house the `js` code used to create a new championship.
 * The component use the [`createChampionship`](https://github.com/dexterneo/ping_pong_wars/wiki/createChampionship-Method) method to add a new championship in the database.

### Routing

[`lib/router.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/lib/router.js#L14)

``` js
Router.route('/championships', {
	name: 'championshipsWrapper',
	waitOn() {
		return subscriptions.subscribe('allChampionships');
	},
	fastRender: true
});
```

`name` : It's the `jade` name of the template

`waitOn()` : We wait to display to page until we subscribe to the `allChampionships` publication

`fastRender` : We by pass the waitOn param to display only the `html` that don't need data

### Publications

[`server/publications/championshipsPublications.js`](https://github.com/dexterneo/ping_pong_wars/blob/master/server/publications/championshipsPublications.js#L6)

``` js
Meteor.publish('allChampionships', function() {
	return Championships.find({}, {
		fields: {
			name: 1,
			public: 1,
			_id: 1
		},
		sort: {
			name: 1
		}
	});
});
``` 

In the `allChampionships` publication we send back all the `name`, `public` properties of the championships. We also sort the championships by `name` A to Z.