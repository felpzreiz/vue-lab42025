<script setup lang = "ts">
import { ref } from 'vue';

interface usuario {
    id: number,
    nome: string,
    senha: string,
}

const nome = ref<string>('Teste');
const senha = ref<string>('123')

const usuarios = ref<usuario[]>([
    {
        id: 1,
        nome: 'teste',
        senha: '123',
    }
])

function inserirUsuario(){
    usuarios.value.push({
        id: usuarios.value.length + 1,
        nome: nome.value,
        senha: senha.value,
    })
}

</script>

<template>
    <div>
        <p>{{ nome }}</p>

        <p>
            <label id="labelUsuario" for="senha">Usuario:</label>
            <input id="usuario" v-model="nome"/>
        </p>
        
        <p>
            <label id="labelSenha" for="senha">Senha:</label>
            <input id="senha" type="password" v-model="senha" />
            <p v-if="senha.length < 5" style="color: red;">
                A senha deve ter pelo menos 5 caracteres
            </p>
        </p>

        <button @click="inserirUsuario">Cadastrar</button>

        <table>
            <thead>
                <tr>
                    <th>Id</th>
                    <th>Nome</th>
                </tr>
            </thead>
            <tbody v-for="i in usuarios">
                <tr>
                    <td>{{ i.id }}</td>
                    <td>{{ i.nome }}</td>
                </tr>
            </tbody>
        </table>
    </div>

</template>

<style>

</style>