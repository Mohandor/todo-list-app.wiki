Ce fichier gère notre base de donnée et les fonctions qui vont avec.

Dans un premier temps on définit le Store avec un nom et la possibilité d'avoir un callback. Cela créait une base de donnée et une nouvelle liste todos si elle il n'y en a pas déjà.
``` JS
function Store(name, callback) {
	callback = callback || function () {};

	this._dbName = name;

	if (!localStorage[name]) {
		var data = {
			todos: []
		};

		localStorage[name] = JSON.stringify(data);
	}

	callback.call(this, JSON.parse(localStorage[name]));
}

```

Deux fonctions pour rechercher un ou tous les éléments sont à disposition.
``` JS
Store.prototype.find = function (query, callback) {
	if (!callback) {
		return;
	}

	var todos = JSON.parse(localStorage[this._dbName]).todos;

	callback.call(this, todos.filter(function (todo) {
		for (var q in query) {
			if (query[q] !== todo[q]) {
				return false;
			}
		}
		return true;
	}));
};

Store.prototype.findAll = function (callback) {
	callback = callback || function () {};
	callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
};
```
Il y a une fonction pour sauvegarder ou mettre à jours les données d'un item de notre base de donnée.
``` JS
Store.prototype.save = function (updateData, callback, id) {
	var data = JSON.parse(localStorage[this._dbName]);
	var todos = data.todos;

	callback = callback || function () {};

	// Generate an ID
	var newId;
	if (todos.length === 0){
		newId = 1;
	} else {
		var ids = [];
		for (var i = 0; i<todos.length; i++){
			ids.push(todos[i].id);
			newId = Math.max(...ids) + 1;
		}
		
	}

	// If an ID was actually given, find the item and update each property
	if (id) {
		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id === id) {
				for (var key in updateData) {
					todos[i][key] = updateData[key];
				}
				break;
			}
		}

		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, todos);
	} else {

		// Assign an ID
		updateData.id = parseInt(newId);


		todos.push(updateData);
		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, [updateData]);
	}
};
```

Il y a une fonction pour supprimer un item de la base avec son id.
``` JS
Store.prototype.remove = function (id, callback) {
	var data = JSON.parse(localStorage[this._dbName]);
	var todos = data.todos;
	var todoId;
	
	for (var i = 0; i < todos.length; i++) {
		if (todos[i].id == id) {
			todoId = todos[i].id;
		}
	}

	for (var i = 0; i < todos.length; i++) {
		if (todos[i].id == todoId) {
			todos.splice(i, 1);
		}
	}

	localStorage[this._dbName] = JSON.stringify(data);
	callback.call(this, todos);
};
```

La dernière fonction de ce fichier permet de supprimer toutes les données et recommencer de zéro.
``` JS
Store.prototype.drop = function (callback) {
	var data = {todos: []};
	localStorage[this._dbName] = JSON.stringify(data);
	callback.call(this, data.todos);
};

```