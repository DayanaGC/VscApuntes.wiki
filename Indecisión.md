##  Templete
Revisa si existe la propiedad img y si existe le da un fondo negro al programa:
```js
<img v-if="img" :src="img" alt="bg">

<div class="bg-dark"></div> 
```

Se realiza un "v-model" a la propiedad "question" y si se cumple la propiedad reactiva "isValidQuestion" se realiza la pregunta junto con la respuesta:
```js
<div class="indecision-container">

        <input
        v-model="question"
         type="text"
         placeholder="Haz una pregunta">
        <p>Recuerda terminar con un signo de interrogacion (?)</p>
        <div>
            <h2>{{ question }}</h2>
            <h1>{{ answer === 'yes' ? 'Si!' : 'No!'}}</h1>
</div>
```

## Declaracion de propiedades

isValidQuestion: Indica si la pregunta es valida.

question: Pregunta que se va a realizar.

answer: Respuesta que se dara.

img: URL de la imagen del api.

```js
export default {
    data() {
        return {
            question: null,
            answer: null,
            img: null
        }
    },
```

## Metodos

Hace una petición al api para tener la respuesta y la imagen de dicha pregunta:
```js
methods: {
       async getAnswer() {

           this.answer = 'Pensando...'

          const { answer, image }= await fetch('https://yesno.wtf/api').then(r => r.json())
          
          this.answer = answer
          this.img = image
        }
    },
```
## Watch
Se encarga de revisar si la pregunta tiene el signo de interrogación "?"
```js
watch: {
       question( value, oldValue ){

           if( !value.includes('?')) return
           //TODO: Realizar peticion http
            this.getAnswer()
       } 
    }
```
EL programa tiene estos estilos:
```html
<style scoped>

    img, .bg-dark {
        height: 100vh;
        left: 0px;
        max-height: 100%;
        max-width: 100%;
        position: fixed;
        top: 0px;
        width: 100vw;
    }

    .bg-dark {
        background-color: rgba(0, 0, 0, 0.4);
    }

    .indecision-container {
        position: relative;
        z-index: 99;
    }
    
    input {
        width: 250px;
        padding: 10px 15px;
        border-radius: 5px;
        border: none;
    }
    input:focus {
        outline: none;
    }

    p {
        color: white;
        font-size: 20px;
        margin-top: 0px;
    }

    h1, h2 {
        color: white;
    }
    
    h2 {
        margin-top: 150px;
    }

</style>
```

