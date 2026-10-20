<script setup>
import { ref } from 'vue';
import { RouterLink, useRouter } from 'vue-router';

const router = useRouter();
const API_URL = 'http://localhost:3000';

const tutor = ref({
  nome: '',
  telefone: '',
  cpfCnpj: '',
  email: '',
  dataNascimento: '',
  rua: '',
  numero: '',
  bairro: '',
  cidade: '',
  estado: '',
  cep: ''
});

const tentativaEnvio = ref(false);
const erroEmail = ref('');

async function buscaCep(cep) {
  if (!cep) return;
  const cepLimpo = cep.replace(/\D/g, '');
  if (cepLimpo.length !== 8) return;

  const resposta = await fetch(`https://viacep.com.br/ws/${cepLimpo}/json/`);
  const dados = await resposta.json();

  if (!dados.erro) {
    tutor.value.rua = dados.logradouro;
    tutor.value.bairro = dados.bairro;
    tutor.value.cidade = dados.localidade;
    tutor.value.estado = dados.uf;
  }
}

function validarEmail(email) {
  if (!email) return '';
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!regex.test(email)) {
    return 'Informe um e-mail válido.';
  }
  return '';
}

async function salvarTutor() {
  tentativaEnvio.value = true;
  erroEmail.value = '';

  if (!tutor.value.nome || !tutor.value.telefone) {
    return;
  }

  const erroEmailMsg = validarEmail(tutor.value.email);
  if (erroEmailMsg) {
    erroEmail.value = erroEmailMsg;
    return;
  }

  await fetch(`${API_URL}/tutores`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(tutor.value),
  });

  router.push('/tutores');
}
</script>

<template>
  <div class="p-4 bg-white">
    <header class="mb-4">
      <h1 class="text-2xl font-bold">Cadastrar Tutor</h1>
      <p class="text-body-secondary mb-0">Preencha os dados para cadastrar um novo tutor.</p>
    </header>

    <form @submit.prevent="salvarTutor" class="row g-3">
      <h4 class="mt-4 border-bottom pb-2">Dados do Tutor</h4>

      <div class="col-md-6">
        <label class="form-label">ID</label>
        <input type="text" class="form-control bg-light" disabled placeholder="Gerado automaticamente" />
      </div>

      <div class="col-md-6">
        <label class="form-label">Nome Completo</label>
        <input type="text" class="form-control" v-model="tutor.nome" placeholder="Digite o nome completo" />
        <small v-if="tentativaEnvio && !tutor.nome" class="text-danger mt-1">
          Ops, campo obrigatório, por favor preencha-o!
        </small>
      </div>

      <div class="col-md-6">
        <label class="form-label">CPF / CNPJ</label>
        <input type="text" class="form-control" v-model="tutor.cpfCnpj" placeholder="Digite o CPF ou CNPJ" maxlength="14" />
      </div>

      <div class="col-md-6">
        <label class="form-label">Telefone / Celular / WhatsApp</label>
        <input type="text" class="form-control" v-model="tutor.telefone" placeholder="(00) 00000-0000" maxlength="11" />
        <small v-if="tentativaEnvio && !tutor.telefone" class="text-danger mt-1">
          Ops, campo obrigatório, por favor preencha-o!
        </small>
      </div>

      <div class="col-md-6">
        <label class="form-label">E-mail</label>
        <input type="text" class="form-control" v-model="tutor.email" placeholder="nome@example.com" />
        <small v-if="erroEmail" class="text-danger mt-1">{{ erroEmail }}</small>
      </div>

      <div class="col-md-6">
        <label class="form-label">Data de Nascimento</label>
        <input type="date" class="form-control" v-model="tutor.dataNascimento" />
      </div>

      <h4 class="mt-4 border-bottom pb-2">Endereço</h4>

      <div class="col-md-8">
        <label class="form-label">Rua</label>
        <input type="text" class="form-control" v-model="tutor.rua" placeholder="Digite o nome da rua" />
      </div>

      <div class="col-md-4">
        <label class="form-label">Número</label>
        <input type="text" class="form-control" v-model="tutor.numero" placeholder="Número" />
      </div>

      <div class="col-md-6">
        <label class="form-label">Bairro</label>
        <input type="text" class="form-control" v-model="tutor.bairro" placeholder="Digite o bairro" />
      </div>

      <div class="col-md-6">
        <label class="form-label">Cidade</label>
        <input type="text" class="form-control" v-model="tutor.cidade" placeholder="Digite a cidade" />
      </div>

      <div class="col-md-6">
        <label class="form-label">Estado</label>
        <select class="form-select" v-model="tutor.estado">
          <option value="" disabled>Selecione</option>
          <option value="SC">SC</option>
          <option value="PR">PR</option>
          <option value="RS">RS</option>
          <option value="SP">SP</option>
        </select>
      </div>

      <div class="col-md-6">
        <label class="form-label">CEP</label>
        <input type="text" class="form-control" v-model="tutor.cep" @blur="buscaCep(tutor.cep)" placeholder="00000-000" maxlength="8" />
      </div>

      <div class="col-12 d-flex justify-content-end gap-2 mt-4">
        <RouterLink class="btn btn-outline-secondary" to="/tutores">Cancelar</RouterLink>
        <button class="btn btn-success" type="submit">Cadastrar Tutor</button>
      </div>
    </form>
  </div>
</template>
