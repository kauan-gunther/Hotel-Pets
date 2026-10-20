<script setup>
import { onMounted, ref } from 'vue';
import { RouterLink } from 'vue-router';

const tutores = ref([]);

const API_URL = 'http://localhost:3000';

async function carregarDados() {
  const respostaTutores = await fetch(`${API_URL}/tutores`);
  tutores.value = await respostaTutores.json();

  console.table(tutores.value);
}

async function removerTutor(id) {
  const confirmarExclusao = window.confirm('Deseja realmente excluir este tutor?');

  if (confirmarExclusao) {
    await fetch(`${API_URL}/tutores/${id}`, {
      method: 'DELETE',
    });
    await carregarDados();
  }
}

onMounted(carregarDados);
</script>

<template>
  <div>
    <header class="mb-4">
      <h1 class="text-2xl font-bold">Listagem de Tutores</h1>
      <p class="text-body-secondary mb-0">
        consulte os tutores e seus pets cadastrados.
      </p>
    </header>

    <RouterLink
      class="btn btn-outline-primary"
      to="tutores/novo"
    >
      Cadastrar Tutor
    </RouterLink>

    <table class="table table-striped table-hover">
      <thead>
        <tr>
          <th>id</th>
          <th>Nome</th>
          <th>Telefone</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="tutor in tutores"
          :key="tutor.id"
        >
          <td>{{ tutor.id }}</td>
          <td>{{ tutor.nome }}</td>
          <td>{{ tutor.telefone }}</td>
          <td>
            <RouterLink :to="`/tutores/${tutor.id}`" class="btn btn-sm">Visualizar</RouterLink>

<button
            class="btn btn-danger btn-sm"
            @click="removerTutor(tutor.id)"
          >
            Remover
          </button>

          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
div {
  padding: 20px;
  background-color: #fff;
}

div > header {
  display: inline-block;
  width: 70%;
}

div > .btn-outline-primary {
  float: right;
  margin-top: 10px;
}

.table {
  clear: both;
  margin-top: 20px;
  vertical-align: middle;
}

tr td .btn-danger,
tr td a {
  margin-right: 5px;
}

tr td a {
  display: inline-block;
  padding: 0.375rem 0.75rem;
  font-size: 1rem;
  color: #0d6efd;
  border: 1px solid #0d6efd;
  border-radius: 0.375rem;
  text-decoration: none;
  transition: all 0.2s ease-in-out;
}

tr td a:hover {
  background-color: #0d6efd;
  color: #fff;
}

.btn-danger {
  padding: 0.375rem 0.75rem;
  font-size: 1rem;
  border-radius: 0.375rem;
}
</style>
