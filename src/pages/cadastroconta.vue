<template>
  <v-container class="d-flex justify-center align-center fill-height">
    <v-form @submit.prevent="salvarConta">
      <v-card class="pa-4" width="500">
        <v-card-title class="text-h6">Cadastro de Conta Bancária</v-card-title>

        <v-select
          v-model="banco"
          :items="bancos"
          label="Banco"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-select>

        <v-text-field
          v-model="agencia"
          label="Agência"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="digitoAgencia"
          label="Dígito da Agência"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="numeroConta"
          label="Número da Conta"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="digitoConta"
          label="Dígito da Conta"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="saldo"
          label="Saldo Inicial"
          prefix="R$"
          type="number"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-text-field
          v-model="dataCriacao"
          label="Data de Criação da Conta"
          type="date"
          :rules="[v => !!v || 'Campo obrigatório']"
          required
        ></v-text-field>

        <v-switch v-model="ativa" label="Conta Ativa"></v-switch>

        <v-btn block class="mt-4" color="primary" type="submit">SALVAR CONTA</v-btn>
      </v-card>
    </v-form>
  </v-container>
</template>

<script setup>
import { ref } from 'vue';

const bancos = ['Banco do Brasil', 'Bradesco', 'Caixa', 'Itaú'];
const banco = ref('');
const agencia = ref('');
const digitoAgencia = ref('');
const numeroConta = ref('');
const digitoConta = ref('');
const saldo = ref('');
const dataCriacao = ref('');
const ativa = ref(true);

const salvarConta = () => {
  if (
    !banco.value ||
    !agencia.value ||
    !digitoAgencia.value ||
    !numeroConta.value ||
    !digitoConta.value ||
    !saldo.value ||
    !dataCriacao.value
  ) {
    alert('Preencha todos os campos!');
  } else {
    alert('Conta cadastrada com sucesso!');
  }
};
</script>