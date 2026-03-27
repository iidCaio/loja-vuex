<template>
  <div>
    <h2>Carrinho</h2>

    <p>Total de itens: {{ cartCount }}</p>

    <button @click="addProduct">
      Adicionar Produto
    </button>

    <ul>
      <li v-for="(item, index) in cart" :key="index">
        {{ item.name }}
      </li>
    </ul>
  </div>
</template>

<script>
import { mapState, mapGetters, mapActions } from 'vuex';

export default {
  computed: {
    ...mapState(['cart']),
    ...mapGetters(['cartItemCount']),

    cartCount() {
      return this.cartItemCount;
    },
  },

  methods: {
    ...mapActions(['addToCart']),

    addProduct() {
      const product = {
        id: Date.now(),
        name: 'Produto Exemplo',
      };

      this.addToCart(product);
    },
  },
};
</script>