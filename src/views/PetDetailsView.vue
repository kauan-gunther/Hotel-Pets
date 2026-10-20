<script setup>
import { onMounted, ref } from 'vue';
import { useRoute, RouterLink } from 'vue-router';

const route = useRoute();
const API_URL = 'http://localhost:3000';
const pet = ref(null);
const tutor = ref(null);

async function carregarPet() {
  const idPet = route.params.id;

  const respostaPet = await fetch(`${API_URL}/pets/${idPet}`);
  pet.value = await respostaPet.json();

  if (pet.value.tutorId) {
    const respostaTutor = await fetch(`${API_URL}/tutores/${pet.value.tutorId}`);
    tutor.value = await respostaTutor.json();
  }
}

onMounted(carregarPet);
</script>

<template>
  <section v-if="pet === null" class="p-4">
    <p>Carregando.....</p>
  </section>

  <section v-else class="p-4 bg-white">
    <header class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <h1 class="text-2xl font-bold">Detalhes do Pet</h1>
        <p class="text-body-secondary mb-0">Visualize as informações do pet e do tutor responsável.</p>
      </div>
      <RouterLink to="/pets" class="btn btn-outline-secondary">Voltar para Pets</RouterLink>
    </header>

    <div class="card p-4 shadow-sm mb-4">
      <h4 class="mb-3">Informações do Pet</h4>
      <p><strong>ID:</strong> {{ pet.id }}</p>
      <p><strong>Nome do Pet:</strong> {{ pet.nome }}</p>
      <p><strong>Espécie:</strong> {{ pet.especie }}</p>
    </div>

    <div class="card p-4 shadow-sm">
      <h4 class="mb-3">Tutor Responsável</h4>
      <div v-if="tutor">
        <p><strong>Nome do Tutor:</strong> {{ tutor.nome }}</p>
        <p><strong>Telefone:</strong> {{ tutor.telefone }}</p>
        <p><strong>E-mail:</strong> {{ tutor.email || 'N/D' }}</p>
      </div>
      <p v-else class="text-muted">Nenhum tutor vinculado a este pet.</p>
    </div>
  </section>
</template>
