<template>
  <div class="hello">
    <h1>listagem de Usuarios</h1>
    <v-data-table
    :headers="campos"
    :items="usuarios"
    :items-per-page="5"
    class="elevation-1"
  >
  <template v-slot:[`item.homem`]="{ item }">
    <v-icon v-if="item.homem">mdi-check-circle</v-icon>
    <v-icon v-else>mdi-close-circle</v-icon>
  </template>  
  </v-data-table> 
  </div>
</template>

<script>
export default {
  name: 'PhUsuarios',
  props: {
    msg: String
  },
  data() {
    return {
      usuarios: [],
      campos: [
        { text: 'Código', value: 'codigo' },
        { text: 'Nome', value: 'nome' },
        { text: 'Idade', value: 'idade' },
        { text: 'É Homem', value: 'homem' },
      ],
    }
  },
  methods: {
    carregarUsuarios() {
      // alert('vai executar a busca')
      fetch('http://localhost:3000/users/listar')
        .then(response => response.json())
        .then(data => {
          this.usuarios = data;
        })
        .catch(error => {
          console.error('Erro ao carregar usuários:', error);
        });
    }
  },
  mounted() {
    this.carregarUsuarios()
  }    
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>
