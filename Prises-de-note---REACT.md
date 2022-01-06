
REACT : 

Plan de la semaine : 

 

REACT -> fonctionnel (hook) 

Approche des composants 

States 

Formulaire 

Rendre joli les interfaces 

Hook avancés 

 

React.js / reactjs.org 

ripogit 

Wappalyzer (chrome) 

Illusion d’une nouvelle page pour fluidifier  

React -> js effectué côté client 

Notejs -> executer du js sur une machine pendant le dévelopepment 

JS évolue pour devenir plus simple pour react et les modes 

 

React -> transforme code js (langage jsx) 

SPA -> single page application 

DOM -> structure / squelette page html 

 

React -> contrôle la totalité de la partie front (dom) 

Concurrent react (Facebook) -> vue.js (opensource) et Angular (Google) 

React + vue.js => bibliothèque js permettant de contrôler html/css 

Angular = framework  

Succès react => communauté / Angular = enterprise ready 

Finalité -> programmer html css js 

AG Grid -> meilleure bibliothèque pour gérer les tableaux 

Npm -> installation de bibliothèque tierce 

 

Rappel JS : 

ES6/BABEL -> compatible avec react 

ES6 -> version et propre à chaque navigateur  

Tester dans plusieurs navigateurs 

Here maps developer 

Hoisting 

Developer.mozilla.org  

2 manières d’export sous js : 

Export anonyme 

 

 

 

Références et types primitifs : 

 

 

Mod : Prettier  ES7 React/Redux/GraphQL 

JetBrains -> webstorm 

 

Mettre .css et .js 

 

Fonction (Hook) qui dit à react de suivre l’évolution d’une valeur pour la mettre à jour 

Import React, { useState } from ‘react’; 

 

 

 

 

 

Pour faire 3 composants qui peuvent être modifiés 

 

import React, { useState } from ‘react’;  

 
 

const [state, setState] = useState ({ 

    decembre: props.decembre, 

    fevrier: props.fevrier, 

    mars: props.mars 

}); 

 
 
 

const clickHandler = () => { 

    console.log(state.title); 

    setState({ 

        ...state, 

        decembre:'janvier' 

    }) 

} 

 

 
PROJET EN GROUPE -> Yohann, Kévin, Florian
Prévoir API, un formulaire, données sous forme de liste, utilisation du state,
Bonus : filtre
Fonction map a tester sur bin

Tableau -> two way data binding


react router

V6 => si on a jamais utilisé React router



 