<script setup>
import { onMounted, ref } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const API_URL = 'http://localhost:3000';
const tutor = ref(null);

async function carregarTutor() {
  const idTutor = route.params.id;

  const respostaTutor = await fetch(`${API_URL}/tutores/${idTutor}`);
  console.log('respostaTutor', respostaTutor    );
  tutor.value = await respostaTutor.json();
  console.log('tutor', tutor.value);
}

onMounted(carregarTutor);
</script>

<template>
  <section v-if="tutor === null">
    <p>Carregandooo.....</p>
  </section>

  <section v-else>
    <h1>Detalhes do Tutor</h1>
    <p>Visualize os dados do tutor e seus pets vinculados.</p>
    <h4>Dados do Tutor</h4>

     <p>Id: {{ tutor.id }}</p>
    <p>Nome Completo: {{ tutor.nome }}</p>
    <p>Telefone: {{ tutor.telefone }}</p>
  </section>
</template>


