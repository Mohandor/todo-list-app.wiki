## Running the tests

Une série de tests unitaires est mise à votre disposition. Pour les utiliser il suffit d'ouvrir le fichier SpecRunner.html se trouvant dans le dossier 'test'.

### Break down into end to end tests

Cette série de tests permet de vérifier le bon fonctionnement des différents fonctionnement de nos to-do lists. Pour cela on utilise jasmine.
``` JS
it('should show completed entries', function () {
  var todo = {title: 'my todo', completed: true};
  setUpModel([todo]);

  subject.setView('#/completed');

  expect(view.render).toHaveBeenCalledWith('setFilter', 'completed');
  expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```