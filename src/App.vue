<template>
<h1>Ma To-do List</h1>
<hr>
<form action="" @submit.prevent="addTask">
    <input type="text" placeholder="Ecrire une tâche" v-model="taskName"> 
    <button :disabled="taskName == 0" @click="addTask">Ajouter tâche</button>
</form>
<div v-if="tasks.length == 0" style="text-align: center;">Vous n'avez aucunes tâche à faire :(</div>
<div v-esle>
<ul>
    <li 
    v-for="task in sortedTasks()"
    :key="task.date"
    :class="{completed: task.completed}"
    >
     <label>
        <input type="checkbox" v-model="task.completed">
        {{ task.title }}
     </label>
    <button v-on:click="deleteTask(task)">Supprimer tâche</button>
</li>
</ul>
<label>
    <input type="checkbox" v-model="hideCompleted">
    Masquer les tâches terminées
</label>
</div>
</template>

<script setup>
import {ref} from 'vue'

const hideCompleted = ref(false)

const taskName = ref('')

const tasks = ref([{
    title: 'Tâche de test',
    completed: true,
    },
    {date: 1,
    title: 'Tâche de test',
    completed: false,
    date: 2
}])

const addTask = () => {
    tasks.value.push({
        title : taskName.value,
        completed : false,
        date : Date.now() 
    })
    taskName.value = ''
}

const deleteTask = (task) => {
    tasks.value = tasks.value.filter(t => t != task)
}

const sortedTasks = () => {
    const sortedTasks = tasks.value.toSorted((a, b) => a.completed > b.completed ? 1 : -1)
    if (hideCompleted.value == true) {
        return sortedTasks.filter(t => t.completed == false)
    }
    return sortedTasks
}




</script>

<style>
h1 {
    text-align: center;
    color: teal;
}

form {
    display: flex;
    justify-content: center;
    gap: 10px;
}

ul {
    text-align: center;
    list-style: none;
}


input {
    background-color: gray;
    
    }

button {
    background-color: teal;
    color: aliceblue;
    border-radius: 20px;
}
.completed {
    opacity: .5;
    text-decoration: line-through;
}


</style>