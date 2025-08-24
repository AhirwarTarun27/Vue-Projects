<template>
  <div class="bg-info rounded p-4 pb-4 m-1">
    <div class="row">
      <div class="col-5">
        <h3>Name : {{ name }}</h3>
        <p>Email : {{ email }}</p>
        <p>Phone : {{ phone }}</p>
      </div>
      <div class="col-3">
        <button
          :class="
            isFavorite
              ? 'btn btn-warning form-control'
              : 'btn btn-success form-control'
          "
          @click="toggleFav"
        >
          {{ isFavorite ? 'Remove from' : 'Add to' }} favorite
        </button>
      </div>
      <div class="col-4">
        <LuckyNumber :max-number="10" />
      </div>
    </div>
    <span class="float-end small" v-if="ownerName != ''">
      *this contact belongs to {{ ownerName }}
    </span>
  </div>
</template>

<script setup>
import LuckyNumber from './LuckyNumber.vue';

// const email = ref('support');
const props = defineProps({
  name: { type: String, required: true },
  ownerName: String,
  phone: Number,
  email: { type: String, required: false, default: 't@t.com' },
  isFavorite: Boolean,
  // toggleFav,
});

const emit = defineEmits(['update-favorite']);

const toggleFav = () => {
  emit('update-favorite', { isFavorite: props.isFavorite, name: props.name });
};
</script>
