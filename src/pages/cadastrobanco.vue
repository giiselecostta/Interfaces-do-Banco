<template>
  <v-container class="d-flex justify-center align-center fill-height">
    <v-form @submit.prevent="salvarBanco">
      <v-card class="pa-4" width="400">
        <v-card-title class="text-h6">Cadastro de Banco</v-card-title>

        <v-text-field
          v-model="numero"
          label="Número do Banco"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="descricao"
          label="Descrição do Banco"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-switch v-model="ativo" label="Banco Ativo?"></v-switch>

        <v-btn block class="mt-4" color="primary" type="submit">SALVAR</v-btn>
      </v-card>
    </v-form>
  </v-container>
</template>

<script setup>
import { ref } from 'vue';

const numero = ref('');
const descricao = ref('');
const ativo = ref(false);

const salvarBanco = () => {
  if (!numero.value || !descricao.value) {
    alert('Preencha todos os campos obrigatórios!');
  } else {
    alert('Banco salvo com sucesso!');
  }
};
</script>