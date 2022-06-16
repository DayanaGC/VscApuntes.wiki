El counter sirve para mostrar el contador del programa.

Este componente recibe un titulo como argumento pero no es obligatorio y muestra el numero por defecto:

```js
<h2>{{ customTitle}}</h2> 
<p> {{ counter}}<sup>2</sup> = {{ squareCounter}}</p>
```
La data es una función de mi componente que regresa una propiedad reactiva y es el contador:

```js
data() {
        return {
            counter: this.start
        }
```
Los metodos son las funciones que se ejecutan para sumar,restar y para calcular el cuadrado del contador:
```js
methods: {
        getSquareValue() {
            return this.counter *this.counter
        },
        increase() {
            this.counter++
        },
        decrease() {
            this.counter--
        },
    },
```









El componente tiene estos estilos:
```css
button{
    background-color: #64BB87;
    border-radius: 5px;
    border: 1px solid black;
    color: black;
    cursor: pointer;
    margin: 0 5px;
    padding: 5px 15px;
    transition: 0.3s ease-in-out;
}

button:hover {
    background-color: #5aa67b;
    transition: 0.3s ease-in-out;
}
```




