//***** RPG Character builder*****

/* 
Hacer una interfaz donde se selecione un tipo de personaje y que llene las estadisticas, que elija su arma o spells
*/

Clase (Base) personaje
// Caracteristicas
* HP
* Fuerza
* Velocidad
* Inteligencia (Magia)

// Metodos
* correr
* curarse

Clase (Derivada) Mago
* HP
* Fuerza
* Velocidad
* Inteligencia
* Spells
* Mana (Nuevo)

// Metodos
* Uses_Spells
* Invocar

Clase (Derivada) Caballero
* HP
* Fuerza
* Velocidad
* Inteligencia
* Armadura (Resistencia)
* Arma

//metodos
* Atacar
* Defenderse

Clase Enemy_Spider 
* HP
* Fuerza
* Velocidad
* Inteligencia
* Veneno

//metodos
* Envenenar


