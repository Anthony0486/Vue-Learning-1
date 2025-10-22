<template>
  <h1 :style="{color: count >= 5 ? 'teal' : 'red'}">Hello from vue</h1> 
  <!-- ":syle=" permet d'ajouter du style à un objet (condition ternaire possible), ":class=" permet d'ajouter une classe à un objet (condition possible avec booléen) -->
  <p v-bind:id="count-3">Compteur : {{ count }}</p> 
  <!-- "v-bind:id="" ou ":id=" Permet de rendre un id dynamique qui prend la valeur de la variable -->
  <button v-on:click="increment">Incrémenter</button>
  <button @click="decrement">Décrémenter</button>
  <!-- "v-on:click=" ou "@click" remplace le .addeventlistener + l'event -->
  <div v-if="count >= 5">Bravo vous avez cliqué plus de 5 fois</div>
  <div v-else>Vous avez cliqué moins de 5 fois</div>
  <hr>   <!-- "<hr> séparateur thématique-->
  <!-- "v-if=/v-else" condition qui ajoute ou supprime l'element dans le DOM "v-show:/v-hide:" ajoute ou enlève une classe CSS pour afficher ou non le contenu -->
  <button @click="sortMovies">Réorganiser</button>
  <form action="" @submit.prevent="addMovie">
      <!-- "@submit=" ajoute une fonction ici addMovie au formulaire, "".prevent" remplace le preventDefault de la fonction -->
    <input type="text" placeholder="Nouveau film" v-model="movieName"> {{ movieName }}
    <button>Ajouter film</button>
  </form>
  <ul>
    <li v-for="movie in movies"
    :key="movie"  
    >   <!-- ":key=" nécéssaire dans le cas ou on utilise une for afin que vue déplace les éléments du DOM au lieu de les réécrire -->
    {{ movie }} 
      <button @click="deleteMovie(movie)">Supprimer film</button>
    </li>
  </ul>
</template>

<script setup>
import {ref} from 'vue'
// ref permet de rendre la variable, l'objet ou le tableau en référence réactive ce qui permet de mettre à jour l'élément en direct
const count = ref(0)
const movieName = ref('')
const movies = ref([
  "Top Gun",
  "Willow",
  "Les Goonies",
  "Robin des bois"
])

const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const sortMovies = () => {
  movies.value.sort((a,b) => a > b ? 1: -1)
}

const deleteMovie = (movie) => {
  movies.value = movies.value.filter(m => m != movie)
}

const addMovie = () => {
  // event.preventDefault() si je n'utilise pas l'attribut prevent de vue directment dans la balise form
  movies.value.push(movieName.value)
  movieName.value = ""
}


</script>

