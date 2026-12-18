<script setup>
fetch('https://jsonplaceholder.typicode.com/posts/1')
    .then(response => response.json())
    .then(json => console.log(json))

async function getPost() {
    console.log("Начало");

    let a = await fetch('https://jsonplaceholder.typicode.com/posts/1')
    a = await a.json()
    console.log(a);

}
getPost()

</script>
<template>

</template>