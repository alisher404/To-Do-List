<script setup>

import {ref} from "vue";

const todoInput = ref("")
const todolist = ref([])

const addTodo = () => {
    const text = todoInput.value.trim();
    if (!text) return

    todolist.value.unshift({
        id: Date.now(),
        text
    })
    todoInput.value = ""
}

const removeTask = (id) => {
    todolist.value = todolist.value.filter(t => t.id !== id)
}
</script>

<template>
    <div class="bg-primary min-vh-100">
        <div class="d-flex justify-content-center align-items-center min-vh-100">
            <div class="bg-light shadow rounded p-4 col-10 col-sm-6 col-lg-4 col-xxl-3 mb-4">
                <div class="d-flex gap-4 pb-5">
                    <input v-model="todoInput" class="form-control">
                    <button @click="addTodo" class="btn btn-primary px-4"><b>Add</b></button>
                </div>
                <div v-for="task in todolist"
                     :key="task.id"
                     class="alert alert-secondary d-flex
                     align-items-center justify-content-between mt-3 px-2 py-2">
                    {{task.text}}
                    <button @click="removeTask(task.id)" type="button" class="btn btn-primary">
                        <i class="bi bi-trash"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>

</style>
