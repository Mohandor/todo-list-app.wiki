Le controller permet de faire le lien entre le model et la view. 

Dans un premier temps on créait notre controller en passant le modal et la view comme argument. Ensuite on bind différent events pour lesquels on va présenter les fonctions plus bas.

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

Fonction permettant de prendre tous les items de la todo list et le afficher dans la page.
``` JS
	Controller.prototype.showAll = function () {
		var self = this;
		self.model.read(function (data) {
			self.view.render('showEntries', data);
		});
	};

```

Controller.prototype.showActive = function () {
	var self = this;
	self.model.read({ completed: false }, function (data) {
		self.view.render('showEntries', data);
	});
};

``` JS
```
``` JS
```
``` JS
```
``` JS
```