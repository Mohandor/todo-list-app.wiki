Ce fichier lance l'application en créant une fonction de création pour une todo list en passant son nom comme argument. Cette fonction créait les éléments nécessaires au fonctionnement de l'application ([storage](https://github.com/Mohandor/todo-list-app/wiki/storage.js), [model](https://github.com/Mohandor/todo-list-app/wiki/model.js), [template](https://github.com/Mohandor/todo-list-app/wiki/template.js), [view](https://github.com/Mohandor/todo-list-app/wiki/view.js) et [controller](https://github.com/Mohandor/todo-list-app/wiki/controller.js)).

``` JS
function Todo(name) {
	this.storage = new app.Store(name);
	this.model = new app.Model(this.storage);
	this.template = new app.Template();
	this.view = new app.View(this.template);
	this.controller = new app.Controller(this.model, this.view);
}

var todo = new Todo('todos-vanillajs');

function setView() {
	todo.controller.setView(document.location.hash);
}
$on(window, 'load', setView);
$on(window, 'hashchange', setView);
```

On créait une todo list pour nom `todo-vanillajs` et on appelle la fonction setView quand on charge la page ou qu'on change le hash ce qui permet à notre application d'afficher la view correspondante (active ou completed par exemple.)