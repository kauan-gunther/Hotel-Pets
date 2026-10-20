<script setup>
import { onMounted, ref } from 'vue';
import { RouterLink } from 'vue-router';

const pets = ref([]);
const tutores = ref([]);
const API_URL = 'http://localhost:3000';

async function carregarDados() {
  const respostaPets = await fetch(`${API_URL}/pets`);
  pets.value = await respostaPets.json();

  const respostaTutores = await fetch(`${API_URL}/tutores`);
  tutores.value = await respostaTutores.json();
}

function nomeDoTutor(tutorId) {
  if (!tutorId) return 'Nenhum tutor vinculado';
  const tutor = tutores.value.find(t => String(t.id) === String(tutorId));
  return tutor ? tutor.nome : 'Nenhum tutor vinculado';
}

async function excluirPet(id) {
  const confirmarExclusao = window.confirm('Deseja realmente excluir este pet?');

  if (confirmarExclusao) {
    await fetch(`${API_URL}/pets/${id}`, {
      method: 'DELETE',
    });
    await carregarDados();
  }
}

onMounted(carregarDados);
</script>

<template>
  <div class="p-4 bg-white">
    <header class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <h1 class="text-2xl font-bold">Listagem de Pets</h1>
        <p class="text-body-secondary mb-0">
          Listagem dos Pets cadastrados no sistema.
        </p>
      </div>

      <RouterLink
        class="btn btn-outline-primary"
        to="/pets/novo"
      >
        Novo pet
      </RouterLink>
    </header>

    <table class="table table-striped table-hover align-middle">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nome</th>
          <th>Espécie</th>
          <th>Tutor</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="pet in pets"
          :key="pet.id"
        >
          <td>{{ pet.id }}</td>
          <td>{{ pet.nome }}</td>
          <td>{{ pet.especie }}</td>
          <td>{{ nomeDoTutor(pet.tutorId) }}</td>
          <td>
            <RouterLink class="btn btn-sm btn-outline-primary me-2" :to="`/pets/${pet.id}`">
              Visualizar
            </RouterLink>
            <button class="btn btn-danger btn-sm" @click="excluirPet(pet.id)">
              Excluir
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template> 
