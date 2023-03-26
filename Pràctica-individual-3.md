En aquesta pràctica havíem de modificar el game_controller.js de la carpeta pi_3 per fer que es tingui en compte el nombre de cartes i la dificultat modificades en la pàgina opcions, així com fer que les cartes es mostrin un cert temps abans de començar la partida.

Per poder realitzar correctament el primer apartat, calia recuperar la configuració guardada en el LocalStorage amb el nom "config" i igualar la dada carda amb la variable num_cards del Vue. Com que en l'script options.js l'array config s'havia de convertir en string mitjançant el codi JSON.stringify, en recuperar-les s'havia de revertir el procés mitjançant JSON.parse.

var configuracio = JSON.parse(localStorage.getItem('config'));
this.num_cards = configuracio.cards;

El segon apartat m'ha generat uns quants problemes que he pogut resoldre gràcies a l'ajuda del professor i he arribat a la conclusió que calia crear un bool que indiqui si la partida ha començat i modificar el created per deixar les cartes mostrades.

for (var i = 0; i < this.items.length; i++){
Vue.set(this.current_card, i, {done: false, texture: this.items[i]});
}

A partir d'aquí, s'havia de crear una nova funció a methods que girés les cartes i marquès que la partida comença (gameStart = true). Això funcionaria gràcies a l'ús de setTimeout dins del created, després del codi mostrat anteriorment i modificant també la funció del watch permetent només el seu funcionament si gameStart = true.

setTimeout(() => {this.turn_cards()}, temps);

methods: {
turn_cards: function(){
	for (var i = 0; i < this.items.length; i++){
		Vue.set(this.current_card, i, {done: false, texture: back});
	}		gameStart = true;
}
},

watch: {
	current_card: function(value){
		if (gameStart){
 //Tot el codi de la funció
}
};

Finalment, per tenir en compte la dificultat, únicament s'ha d'incloure un if dins del created que modifiqui el temps del setTimeout i els punts que descompta cada error. Cal recalcar que aquestes dues dades s'han de convertir en variables a l'inici del Vue:

temps: 3000,
resta: 20

if (configuracio.dificulty == "easy"){
	temps = 3000;
	resta = 20;
}
else if (configuracio.dificulty == "normal"){
	temps = 2000;
	resta = 30;
}
else if (configuracio.dificulty == "hard"){
	temps = 1000;
	resta = 40;
}

Després de realitzar la pràctica he arribat a la conclusió que, tot i que el funcionament del Vue és relativament fàcil, he de tenir en compte les petites coses que poden donar errors com l'ús de triple igual, les variables dins de les funcions o l'ús dels this per referir-se a funcions.
He pogut acabar-la satisfactòriament, entenent tots els punts que es demanaven i perquè certes coses em donaven error.