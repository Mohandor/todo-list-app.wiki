Le controller permet de faire le lien entre le model et la view. 

Dans un premier temps on créait notre controller en passant le model et la view comme argument. Ensuite on bind différent events pour lesquels on va présenter les fonctions plus bas.

``` JS
function Controller(model, view) {
	var self = this;
	self.model = model;
	self.view = view;

	self.view.bind('newTodo', function (title) {
		self.addItem(title);
	});

	self.view.bind('itemEdit', function (item) {
		self.editItem(item.id);
	});

	self.view.bind('itemEditDone', function (item) {
		self.editItemSave(item.id, item.title);
	});

	self.view.bind('itemEditCancel', function (item) {
		self.editItemCancel(item.id);
	});

	self.view.bind('itemRemove', function (item) {
		self.removeItem(item.id);
	});

	self.view.bind('itemToggle', function (item) {
		self.toggleComplete(item.id, item.completed);
	});

	self.view.bind('removeCompleted', function () {
		self.removeCompletedItems();
	});

	self.view.bind('toggleAll', function (status) {
		self.toggleAll(status.completed);
	});
}
```
Fonction permettant d'initialiser la view avec le hash.
``` JS
Controller.prototype.setView = function (locationHash) {
	var route = locationHash.split('/')[1];
	var page = route || '';
	this._updateFilterState(page);
};
```

Fonctions permettant de prendre tous les items de la todo list et le afficher dans la page. Il y a aussi une version `showActive `pour les items actifs et `showCompleted `pour les items complétés.
``` JS
	Controller.prototype.showAll = function () {
		var self = this;
		self.model.read(function (data) {
			self.view.render('showEntries', data);
		});
	};

Controller.prototype.showActive = function () {
	var self = this;
	self.model.read({ completed: false }, function (data) {
		self.view.render('showEntries', data);
	});
};

Controller.prototype.showCompleted = function () {
	var self = this;
	self.model.read({ completed: true }, function (data) {
		self.view.render('showEntries', data);
	});
};
```

Fonction permettant d'ajouter un nouvel item à la liste avec un nom comme argument.
``` JS
Controller.prototype.addItem = function (title) {
	var self = this;

	if (title.trim() === '') {
		return;
	}

	self.model.create(title, function () {
		self.view.render('clearNewTodo');
		self._filter(true);
	});
};
```

Fonctions permettant la gestion de la modification d'items. La première lance la modification, la seconde la réalise et la troisième gère l'annulation.

``` JS
Controller.prototype.editItem = function (id) {
	var self = this;
	self.model.read(id, function (data) {
		self.view.render('editItem', {id: id, title: data[0].title});
	});
};

Controller.prototype.editItemSave = function (id, title) {
	var self = this;

	while (title[0] === " ") {
		title = title.slice(1);
	}

	while (title[title.length-1] === " ") {
		title = title.slice(0, -1);
	}

	if (title.length !== 0) {
		self.model.update(id, {title: title}, function () {
			self.view.render('editItemDone', {id: id, title: title});
		});
	} else {
		self.removeItem(id);
	}
};

Controller.prototype.editItemCancel = function (id) {
	var self = this;
	self.model.read(id, function (data) {
		self.view.render('editItemDone', {id: id, title: data[0].title});
	});
};
```

Les deux fonctions permettant de supprimer des items de la liste, la première n'importe lequel avec un id et la second tous les items complétés.
``` JS
Controller.prototype.removeItem = function (id) {
	var self = this;
	var items;
	self.model.read(function(data) {
		items = data;
	});

	items.forEach(function(item) {
		if (item.id === id) {
			console.log("Element with ID: " + id + " has been removed.");
		}
	});

	self.model.remove(id, function () {
		self.view.render('removeItem', id);
	});

	self._filter();
};

Controller.prototype.removeCompletedItems = function () {
	var self = this;
	self.model.read({ completed: true }, function (data) {
		data.forEach(function (item) {
			self.removeItem(item.id);
		});
	});

	self._filter();
};
```

Fonctions permettant de changer les items en complété, la première un item avec un id et la seconde tous les items qui ne le sont pas déjà.
``` JS
Controller.prototype.toggleComplete = function (id, completed, silent) {
	var self = this;
	self.model.update(id, { completed: completed }, function () {
		self.view.render('elementComplete', {
			id: id,
			completed: completed
		});
	});

	if (!silent) {
		self._filter();
	}
};

Controller.prototype.toggleAll = function (completed) {
	var self = this;
	self.model.read({ completed: !completed }, function (data) {
		data.forEach(function (item) {
			self.toggleComplete(item.id, completed, true);
		});
	});

	self._filter();
};
```