###  Primero llamar instancia del axios

```js
import axios from 'axios'
```

### Archivo PokemonApi

```js
const pokemonApi = axios.create({
    baseURL: 'https://pokeapi.co/api/v2/pokemon'

})

export default pokemonApi
```

