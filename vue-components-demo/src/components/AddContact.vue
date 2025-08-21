<template>
  <div class="container border rounded p-2">
    <div class="text-center text-white">Add New Contact</div>

    <form action="">
      <div class="row">
        <div class="col-4">
          <input
            type="text"
            class="form-control"
            v-model="contact.name"
            placeholder="Name"
          />
        </div>
        <div class="col-4">
          <input
            type="text"
            class="form-control"
            v-model="contact.email"
            placeholder="Email"
          />
        </div>
        <div class="col-4">
          <input
            type="text"
            class="form-control"
            v-model.number="contact.phone"
            placeholder="Phone"
          />
        </div>
        <div class="col-6 offset-3 p-2">
          <button
            type="submit"
            class="btn btn-secondary w-100"
            @click.prevent="addContact"
          >
            Add Contact
          </button>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const emitContact = defineEmits(['add-contact']);
console.log('emitContact:', emitContact);

const props = defineProps({
  name: { type: String, required: true },
  ownerName: String,
  phone: Number,
  email: { type: String, required: false, default: 't@t.com' },
  isFavorite: Boolean,
  // toggleFav,
});

const addContact = () => {
  console.log('add-contact:');
  emitContact('add-contact', {
    ownerName: contact.ownerName,
    name: contact.name,
    email: contact.email,
    phone: contact.phone,
  });
};

const contact = reactive({
  name: '',
  phone: '',
  email: '',
});

// const addContact = () => {
//   console.log(contact);
//   (contact.email = ''), (contact.name = ''), (contact.phone = '');
// };
</script>
