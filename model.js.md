Le fichier model.js gère le model et ses fonctions qui permettent de gérer le CRUD (Create, Read, Uptade and Delete) des nos items.

Pour ça il faut qu'il soit relier au storage donc on créer notre objet comme ceci.
``` JS
function Model(storage) {
	this.storage = storage;
}
```
Fonction permettant de créer un nouvel item avec un titre et la possibilité d’avoir un callback.
``` JS
Model.prototype.create = function (title, callback) {
	title = title || '';
	callback = callback || function () {};

	var newItem = {
		title: title.trim(),
		completed: false
	};

	this.storage.save(newItem, callback);
};
```
Fonction permettant de trouver un model dans le storage avec deux arguments possible, une query (un id par exemple) et un callbak. Si aucune query n'est donné cela va trouver toutes les données du storage.
``` JS
Model.prototype.read = function (query, callback) {
	var queryType = typeof query;
	callback = callback || function () {};

	if (queryType === 'function') {
		callback = query;
		return this.storage.findAll(callback);
	} else if (queryType === 'string' || queryType === 'number') {
		query = parseInt(query, 10);
		this.storage.find({ id: query }, callback);
	} else {
		this.storage.find(query, callback);
	}
};
```
La première fonction permet de mettre à jour un item. La seconde permet de supprimer un item et la dernière de supprimer tous les items.
``` JS
Model.prototype.update = function (id, data, callback) {
	this.storage.save(data, callback, id);
};

Model.prototype.remove = function (id, callback) {
	this.storage.remove(id, callback);
};

Model.prototype.removeAll = function (callback) {
	this.storage.drop(callback);
};
```

Cette fonction nous permet d'obtenir le compte des todos et d'effectuer une fonction callback avec ce compte.
``` JS
Model.prototype.getCount = function (callback) {
	var todos = {
		active: 0,
		completed: 0,
		total: 0
	};

	this.storage.findAll(function (data) {
		data.forEach(function (todo) {
			if (todo.completed) {
				todos.completed++;
			} else {
				todos.active++;
			}

			todos.total++;
		});
		callback(todos);
	});
};
```
