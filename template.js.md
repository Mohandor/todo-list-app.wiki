LE fichier template.js nous apporte un template de base pour les items de notre todo list et nous permet de le mettre en place dans l'application.

Pour commencer on définit un template par défaut pour nos todo.
```JS
function Template() {
	this.defaultTemplate
	=	'<li data-id="{{id}}" class="{{completed}}">'
	+		'<div class="view">'
	+			'<input class="toggle" type="checkbox" {{checked}}>'
	+			'<label>{{title}}</label>'
	+			'<button class="destroy"></button>'
	+		'</div>'
	+	'</li>';
}
```

Cette fonction nous permet d'afficher un item dans notre application.
```JS
Template.prototype.show = function (data) {
	var i, l;
	var view = '';

	for (i = 0, l = data.length; i < l; i++) {
		var template = this.defaultTemplate;
		var completed = '';
		var checked = '';

		if (data[i].completed) {
			completed = 'completed';
			checked = 'checked';
		}

		template = template.replace('{{id}}', data[i].id);
		template = template.replace('{{title}}', escape(data[i].title));
		template = template.replace('{{completed}}', completed);
		template = template.replace('{{checked}}', checked);

		view = view + template;
	}

	return view;
};
```

Cette fonction affiche un compteur pour les todos qu'il reste à faire (active).
```JS
Template.prototype.itemCounter = function (activeTodos) {
	var plural = activeTodos === 1 ? '' : 's';

	return '<strong>' + activeTodos + '</strong> item' + plural + ' left';
};
```

Cette fonction permet de mettre à jours le bouton qui permet de supprimer les todos effectués.
```JS
Template.prototype.clearCompletedButton = function (completedTodos) {
	if (completedTodos > 0) {
		return 'Clear completed';
	} else {
		return '';
	}
};
```
```JS
```