##  Template

El div tiene dos imagenes en la primera solo muestra la silueta del pokemon y en la segunda solo sale cuando eligen una opcion.

```js
<div class="pokemon-container">
    
    <img :src="imgSrc"
     class="hidden-pokemon"
        alt="pokemon">
    <img v-if="showPokemon"
         :src="imgSrc"
         class="fade-in"
         alt="pokemon">

</div>
```
## Script
`src` es la imagen la cual recibe el `pokemonId` que es el pokemon que tiene que adivinar
```js
export default {
    props: {
        pokemonId: {
            type: Number,
            required: true
        },
        showPokemon: {
            type: Boolean,
            required: true,
            default: false
        }
    },
    computed: {
        imgSrc() {
            return`https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/${ this.pokemonId }.svg`
        }
    }

}
```
## Style
```html
<style scoped>
/* Pokemon Picture */
.pokemon-container {
    height: 200px;
    display: flex;
    justify-content: center;
} 
img {
    height: 200px;
    position: absolute;
    user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    -webkit-user-drag: none;
    -webkit-user-select: none;
}
.hidden-pokemon {
    filter: brightness(0);
}

</style>
```