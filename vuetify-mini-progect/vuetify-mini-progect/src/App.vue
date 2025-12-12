<script setup>
import { ref } from "vue";

const drawer = ref(false);
const message = ref("Hello Vuetify!");
const selected = ref("Item 1");
const slider = ref(50);
const switch1 = ref(true);
const counter = ref(0);
const alertVisible = ref(false);
const menuItems = [
  { title: "Home", icon: "mdi-home", value: "home" },
  { title: "About", icon: "mdi-information", value: "about" },
  { title: "Settings", icon: "mdi-cog", value: "settings" },
];

const items = ["Item 1", "Item 2", "Item 3", "Item 4"];

const people = [
  { name: "John Doe", age: 28, status: "Active" },
  { name: "Jane Smith", age: 32, status: "Active" },
  { name: "Bob Johnson", age: 45, status: "Inactive" },
];

const alertMessage = ref("This is an alert message!");

const showAlert = () => {
  alertVisible.value = true;
  setTimeout(() => {
    alertVisible.value = false;
  }, 3000);
};
</script>

<template>
  <v-app>
    <v-app-bar color="primary" prominent>
      <v-app-bar-nav-icon
        variant="text"
        @click.stop="drawer = !drawer"
      ></v-app-bar-nav-icon>
      <v-toolbar-title>Vuetify Mini Project</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn variant="text" icon="mdi-magnify"></v-btn>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" temporary>
      <v-list>
        <v-list-item
          v-for="item in menuItems"
          :key="item.title"
          :prepend-icon="item.icon"
          :title="item.title"
          :value="item.value"
        ></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-main>
      <v-container class="mt-5">
        <h1 class="text-h4 mb-4">Welcome to Vuetify 3</h1>

        <v-row>
          <v-col cols="12" md="6">
            <v-card class="pa-4">
              <v-card-title class="text-h5">Components Demo</v-card-title>

              <v-card-text>
                <v-text-field
                  v-model="message"
                  label="Enter text"
                  placeholder="Type something..."
                  class="mb-4"
                ></v-text-field>

                <v-select
                  v-model="selected"
                  :items="items"
                  label="Select item"
                  class="mb-4"
                ></v-select>

                <v-slider
                  v-model="slider"
                  label="Slider"
                  min="0"
                  max="100"
                  class="mb-4"
                ></v-slider>

                <v-switch
                  v-model="switch1"
                  label="Enable feature"
                  color="primary"
                  class="mb-4"
                ></v-switch>

                <v-btn color="primary" @click="showAlert" class="mr-2">
                  Show Alert
                </v-btn>

                <v-btn color="success" @click="counter++">
                  Counter: {{ counter }}
                </v-btn>
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card class="pa-4">
              <v-card-title class="text-h5">Data Table</v-card-title>
              <v-card-text>
                <v-table density="compact">
                  <thead>
                    <tr>
                      <th>Name</th>
                      <th>Age</th>
                      <th>Status</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="person in people" :key="person.name">
                      <td>{{ person.name }}</td>
                      <td>{{ person.age }}</td>
                      <td>
                        <v-chip
                          :color="
                            person.status === 'Active' ? 'success' : 'grey'
                          "
                        >
                          {{ person.status }}
                        </v-chip>
                      </td>
                    </tr>
                  </tbody>
                </v-table>
              </v-card-text>
            </v-card>

            <v-alert
              v-if="alertVisible"
              type="info"
              title="Notification"
              :text="alertMessage"
              class="mt-4"
            ></v-alert>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <v-footer app class="justify-center">
      <span class="text-caption"
        >Vuetify Mini Project © {{ new Date().getFullYear() }}</span
      >
    </v-footer>
  </v-app>
</template>

<style scoped>
/* Минимальные стили */
html, body {
  margin: 0;
  padding: 0;
}
