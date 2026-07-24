<template>
  <div class="q-pa-md">
    <div class="q-gutter-y-md column" style="max-width: 300px">
<<<<<<< HEAD
      <q-input color="purple" v-model="text" label="Label">
=======
      <q-input color="purple-12" v-model="text" label="ลาเบ้ล 1">
>>>>>>> iss53
        <template v-slot:prepend>
          <q-icon name="event" />
        </template>
      </q-input>

<<<<<<< HEAD
      <q-input color="purple" filled v-model="text" label="Label">
=======
      <q-input color="teal" filled v-model="text" label="หกเจ็ด">
>>>>>>> iss53
        <template v-slot:prepend>
          <q-icon name="event" />
        </template>
      </q-input>

      <q-input
        color="grey-3"
        label-color="orange"
        outlined
        v-model="text"
        label="Label"
      >
        <template v-slot:append>
          <q-icon name="event" color="orange" />
        </template>
      </q-input>

      <q-input
        color="lime-11"
        bg-color="green"
        filled
        v-model="text"
        label="เห็ดจก"
      >
        <template v-slot:prepend>
          <q-icon name="event" />
        </template>
      </q-input>

      <q-input color="teal" outlined v-model="text" label="จกเห็ด">
        <template v-slot:append>
          <q-avatar>
            <img src="https://cdn.quasar.dev/logo-v2/svg/logo.svg" />
          </q-avatar>
        </template>
      </q-input>

      <q-input
        color="pink"
        standout
        bottom-slots
        v-model="text"
        label="พิมพ์จาก iphone 67 pro max"
        counter
        clearable
      >
        <template v-slot:prepend>
          <q-icon name="place" />
        </template>
        <template v-slot:append>
          <q-icon name="favorite" />
        </template>

        <template v-slot:hint> Field hint </template>
      </q-input>
    </div>
  </div>

  <img src="../assets/67-3x.gif" alt="">
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')

console.log("67")
</script>