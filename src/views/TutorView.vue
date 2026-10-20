<script setup>
import { onMounted, ref, computed } from 'vue';
import { RouterLink } from 'vue-router';

const tutores = ref([]);
const pets = ref([]);
const termoPesquisa = ref('');
const API_URL = 'http://localhost:3000';

async function carregarDados() {
  const respostaTutores = await fetch(`${API_URL}/tutores`);
  tutores.value = await respostaTutores.json();

  const respostaPets = await fetch(`${API_URL}/pets`);
  pets.value = await respostaPets.json();
}

function petsDoTutor(tutorId) {
  return pets.value.filter(pet => String(pet.tutorId) === String(tutorId));
}

function listarNomesPets(tutorId) {
  const meusPets = petsDoTutor(tutorId);
  if (meusPets.length === 0) return 'Nenhum pet vinculado';
  return meusPets.map(p => p.nome).join(' / ');
}

const tutoresFiltrados = computed(() => {
  if (!termoPesquisa.value) return tutores.value;
  const termo = termoPesquisa.value.toLowerCase();
  return tutores.value.filter(tutor =>
    tutor.nome?.toLowerCase().includes(termo) ||
    tutor.cpfCnpj?.toLowerCase().includes(termo) ||
    tutor.email?.toLowerCase().includes(termo)
  );
});

async function excluirTutor(id) {
  const meusPets = petsDoTutor(id);
  if (meusPets.length > 0) {
    alert('Ops! Este tutor tem pets vinculados, remova os pets primeiro.');
    return;
  }

  const confirmado = window.confirm('Deseja realmente remover este tutor?');
  if (confirmado) {
    await fetch(`${API_URL}/tutores/${id}`, {
      method: 'DELETE',
    });
    carregarDados();
  }
}

onMounted(() => {
  carregarDados();
});
</script>

<template>
  <div class="p-4 bg-white">
    <header class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <h1 class="text-2xl font-bold">Listagem de Tutores</h1>
        <p class="text-body-secondary mb-0">Consulte os tutores cadastrados e seus pets.</p>
      </div>
      <RouterLink class="btn btn-primary" to="/tutores/novo">
        + Cadastrar Tutor
      </RouterLink>
    </header>

    <div class="mb-4">
      <input
        type="text"
        class="form-control"
        v-model="termoPesquisa"
        placeholder="Pesquisar tutor por nome, CPF/CNPJ ou e-mail"
      />
    </div>

    <table class="table table-striped table-hover align-middle">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nome Completo</th>
          <th>CPF / CNPJ</th>
          <th>Telefone</th>
          <th>E-mail</th>
          <th>Pets (Quantidade)</th>
          <th>Nomes dos Pets</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="tutor in tutoresFiltrados" :key="tutor.id">
          <td>{{ tutor.id }}</td>
          <td>{{ tutor.nome }}</td>
          <td>{{ tutor.cpfCnpj || '***.***.***-**' }}</td>
          <td>{{ tutor.telefone }}</td>
          <td>{{ tutor.email || '-' }}</td>
          <td>{{ petsDoTutor(tutor.id).length }}</td>
          <td>{{ listarNomesPets(tutor.id) }}</td>
          <td>
            <RouterLink class="btn btn-primary btn-sm me-2" :to="`/tutores/${tutor.id}`">
              Visualizar
            </RouterLink>
            <button class="btn btn-danger btn-sm" @click="excluirTutor(tutor.id)">
              Remover
            </button>
          </td>
        </tr>
      </tbody>
    </table>
    <p class="text-muted small mt-3">Exibindo {{ tutoresFiltrados.length }} tutores</p>
  </div>
</template>
