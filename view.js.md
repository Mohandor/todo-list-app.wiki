Notre fichier view.js nous permet de gérer les évenement de notre todo list.


Dans un premier temps on définit notre view avec un template comme argument. Il y a les deux touches pour ajouter ou annuler des todos. Et les éléments du DOM auquel on va appliquer nos événements. 
```JS
function View(template) {
	this.template = template;

	this.ENTER_KEY = 13;
	this.ESCAPE_KEY = 27;

	this.$todoList = qs('.todo-list');
	this.$todoItemCounter = qs('.todo-count');
	this.$clearCompleted = qs('.clear-completed');
	this.$main = qs('.main');
	this.$footer = qs('.footer');
	this.$toggleAll = qs('.toggle-all');
	this.$newTodo = qs('.new-todo');
}
```

Cette fonction permet de retirer un item de la liste avec son id.
```JS
View.prototype._removeItem = function (id) {
	var elem = qs('[data-id="' + id + '"]');

	if (elem) {
		this.$todoList.removeChild(elem);
	}
};
```

Cette fonction permet de gérer l'affichage du bouton Clear Completed.
```JS
View.prototype._clearCompletedButton = function (completedCount, visible) {
	this.$clearCompleted.innerHTML = this.template.clearCompletedButton(completedCount);
	this.$clearCompleted.style.display = visible ? 'block' : 'none';
};
```

Cette fonction permet de gérer le filtre des todos affichés.
```JS
View.prototype._setFilter = function (currentPage) {
	qs('.filters .selected').className = '';
	qs('.filters [href="#/' + currentPage + '"]').className = 'selected';
};
```
```JS
```
```JS
```
```JS
```
```JS
```
```JS
```
```JS
```
```JS
```