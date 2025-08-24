<template>
  <div class="bg-black text pt-3">
    <div class="container">
      <div class="text-white flot-end">
        Contact Owner Name : <input type="text" v-model="ownerName" />
      </div>
      <br /><br />
      Contact owner name : <input type="text" v-model="ownerName" />
      <AddContact @add-contact="addContact($event)" />
      <div class="row">
        <div class="col-12" v-for="contact in contacts">
          <Contact
            :name="contact.name"
            :phone="+contact.phone"
            :ownerName="contact.ownerName"
            :isFavorite="contact.isFavorite"
            @update-favorite="contact.isFavorite = handleFavorite($event)"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue';
import Contact from './components/Contact.vue';
import AddContact from './components/AddContact.vue';
import LuckyNumber from './components/LuckyNumber.vue';

const ownerName = ref('Tarun');

const contacts = reactive([
  {
    name: "John's Cafe",
    phone: '9876543210',
    ownerName: ownerName,
    isFavorite: true,
  },
  {
    name: 'Green Grocers',
    phone: '9123456780',
    ownerName: ownerName,
    isFavorite: false,
  },
  {
    name: 'Tech Solutions',
    phone: '9988776655',
    ownerName: ownerName,
    isFavorite: true,
  },
  {
    name: 'Happy Travels',
    phone: '9090909090',
    ownerName: ownerName,
    isFavorite: false,
  },
  {
    name: 'City Pharmacy',
    phone: '8001234567',
    ownerName: ownerName,
    isFavorite: true,
  },
]);

console.log('con', contacts);

const addContact = (contact) => {
  console.log('contact:');
  contact.ownerName = ownerName.value;
  contact.isFavorite = false;
  contacts.unshift(contact);
};

const handleFavorite = (isFavFromChildComp) => {
  console.log('isFavFromChildComp:', isFavFromChildComp);
  return !isFavFromChildComp.isFavorite;
};
</script>
