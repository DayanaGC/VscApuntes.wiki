## Templete
### estructura de la aplicacion
`v-for` como tarda un poco al hacer la peticion al pokemonApi aparece un Espere por favor... 

`pokemonPicture` recibe el pokemonId para mostrar la imagen o no

`pokemonOptions` verifica la respuesta que dieron

y el botono espera un click para un nuevo juego
```js
<h1 v-if="!pokemon">Espere por favor...</h1>

<div v-else>
    <div class="pokemon">
        <h1>¿Quien es este pokemon?</h1>

        <PokemonPicture 
        :pokemonId=" pokemon.id " 
        :showPokemon="showPokemon" 
        
        />

        <PokemonOptions 
            :pokemons="pokemonArr"
            @selection="checkAnswer"
        />

        <template v-if="showAnswer">
        <h2 class="fade-in" >{{ message }}</h2>
        <button @click="newGame">
            Nuevo Juego
        </button>
```
## Script
Importación de los componentes que se ocupan
```js
import PokemonOptions from '@/components/PokemonOptions'
import PokemonPicture from '@/components/PokemonPicture'
import getPokemonOptions from '@/assets/helpers/getPokemonOptions'
```
### exportación de variables

`pokemonArr`Los 4 pokemones que se mostraran en la app

`pokemon`el pokemon que tiene que adivinar

`showPokemon`opcion para mostrar la imagen

`showAnswer`Respuesta que se da si adivina la imagen

`menssage`mensaje que se da para saber si perdio o gano
```js
export default {
    components: {PokemonOptions, PokemonPicture },
    data() {
        return {
        pokemonArr: [],
        pokemon: null,
        showPokemon: false,
        showAnswer: false,
        message: ''
        }
    },
```
### Methods
`mixPokemonArr`espera a los 4 pokemones para elegir uno al azar para que el usuario tenga que adivinarlo 

`checkAnswer`Revisa si la opcion que eligió el usuario es correcta o no

`newGame`Reinicia todo para iniciar un nuevo juego con nuevos pokemones
```js
methods: {
        async mixPokemonArr() {
            this.pokemonArr = await getPokemonOptions()

           const rndInt = Math.floor( Math.random() * 4 )
            this.pokemon = this.pokemonArr[ rndInt ]
        },
        checkAnswer( selectedId ) {
            this.showPokemon = true
            this.showAnswer = true

            if( selectedId === this.pokemon.id ) {
                this.message = `Correcto,${ this.pokemon.name}`
            }else {
                this.message = `Oops, era ${ this.pokemon.name}`
            }
        },
        newGame() {
            this.showPokemon = false
            this.showAnswer  = false
            this.pokemonArr  = []
            this.pokemon     = null
            this.mixPokemonArr()

        }
    },
    mounted() {
        this.mixPokemonArr()
    }
```
## Style

```html

<style>


h2 {
    margin-right: -5%;
    margin-top: opx;
}
.wait {
    display: flex;
    align-content: center;
    flex-direction: column;
    align-items: center;
}
.game {
    display: flex;
    align-content: center;
    flex-direction: column;
    align-items: center;
}
.game img {
    margin: auto 10px;
}
button {
    font-size: 1em;
    padding: 1em 2em;
    /* margin-left: 100vw; */
    margin-top: 0px;
    margin-right: -5%;
    -webkit-appearance: none;
    appearance: none;
    background-color: #34495e;
    color: #fff;
    border-radius: 4px;
    border: none;
    cursor: pointer;
    position: relative;
    transition: all;
} 
button:hover {
    /* color: #000; */
    background-color: #6a5acd;
    transition: backgroud-color ease-in 0.25s, color ease-in 0.25s;
}


</style>
```

