# Handlebars
(notes every thing between " " is taken from the page)
Definition: "Handlebars.js is a popular templating engine that is powerful, simple to use and has a large community based on the Mustache template language>"
## Adding it to your project
to add Handlebars you need to go the the website and download the latest version or use the CDN hosted version .
## Templates
the recommended way is to use the script tag.
"The templates have an easy to grasp syntax. They can contain HTML and text, mixed with Handlebars expressions. Expressions are wrapped in double or triple curly braces {{}}." 

  ## Expressions

"To build up from the previous example, any data that you print out in an {{ }} expression, will automatically get HTML escaped by handlebars. This is a great security feature, but some times you might wish to print raw HTML. In this case you will use the triple curly brace expression {{{ }}}."
## Context
"Handlebars builds on the best features of Mustache. And one these is the concept of context - the object where properties you include in curly braces are looked up. Every template you write has a context. On the top level, this is the JavaScript object that you pass to the compiled template. But helpers like #each or #with modify it, so that you can access the properties of the iterated object directly. The next example will make things clearer."
## Helpers
"Handlebars doesn't allow you to write JavaScript directly within templates. Instead, it gives you helpers. These are JavaScript functions that you can call from your templates, and help you reuse code and create complex templates. To call a helper, just use it as an expression - {{helpername}}. You can pass parameters as well - {{helpername 12345}}, which are passed as parameters to your helper function.
To create a helper, use the registerHelper function. See the example below, which demonstrates a creating a helper, and a number of Handlebars' built-in ones:"

# THe Flexbox
The flexbox is a model of the setting.
Pour cela, il suffit d'appliquer la propriété d'affichage: flex un conteneur et tous ses enfants deviennent des boites flexibles.
nous distinguons:
  la propriété flex-direction nous permet de définir l'axe principal des éléments flexibles avec les directions: ligne, ligne-inverse, colonne, colonne-inverse ...
la propriété de l'ordre permet de choisir l'ordre d'affichage des éléments ...