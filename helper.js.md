Le helper.js comme son nom l'indique est là pour apporter de l'aide. Il apporte des sélecteurs d’éléments et des constructeurs d’éventement.

Ces deux fonctions nous permettent de sélectionner les éléments avec leur querySelector. La première un élément et la seconde tous les éléments.
```JS
window.qs = function (selector, scope) {
	return (scope || document).querySelector(selector);
};
window.qsa = function (selector, scope) {
	return (scope || document).querySelectorAll(selector);
};
```

Fonctions permettant d'ajouter un event et d'y ajouter un handler.
```JS
// addEventListener wrapper:
window.$on = function (target, type, callback, useCapture) {
	target.addEventListener(type, callback, !!useCapture);
};

window.$delegate = function (target, selector, type, handler) {
	function dispatchEvent(event) {
		var targetElement = event.target;
		var potentialElements = window.qsa(selector, target);
		var hasMatch = Array.prototype.indexOf.call(potentialElements, targetElement) >= 0;

		if (hasMatch) {
			handler.call(targetElement, event);
		}
	}

	// https://developer.mozilla.org/en-US/docs/Web/Events/blur
	var useCapture = type === 'blur' || type === 'focus';

	window.$on(target, type, dispatchEvent, useCapture);
};
```
Fonction permettant de sélectionner le parent d'un élément.
```JS
window.$parent = function (element, tagName) {
	if (!element.parentNode) {
		return;
	}
	if (element.parentNode.tagName.toLowerCase() === tagName.toLowerCase()) {
		return element.parentNode;
	}
	return window.$parent(element.parentNode, tagName);
};
```

