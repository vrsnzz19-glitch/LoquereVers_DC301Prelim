<template>
  <div class="container">

    <h1>Hospital Patient Monitoring System</h1>

    <img :src="hospitalImage" width="300" />

    <PatientProfile :patient="patient"/>

    <h3>
      Patient Status:
      <span :class="patient.admitted ? 'green' : 'red'">
        {{ patient.admitted ? "Admitted" : "Discharged" }}
      </span>
    </h3>

    <h3>Checkups: {{ checkups }}</h3>

    <button @click="checkups++">
      Add Checkup
    </button>

    <button @click="removeCheckup">
      Remove Checkup
    </button>

    <MedicineList
      :patient="patient"
      :medicines="medicines"
    />

    <h3>
      Classification:
      {{ medicines.length >= 5 ? "Stable" : "Critical" }}
    </h3>

  </div>
</template>

<script setup>
import { ref } from "vue"

import PatientProfile from "./components/PatientProfile.vue"
import MedicineList from "./components/MedicineList.vue"

import hospitalImage from "./assets/hospital.jpg"

const patient = {
  name: "Juan Dela Cruz",
  id: "P-1001",
  room: "Room 205",
  doctor: "Dr. Santos",
  admitted: true
}

const medicines = [
  "Paracetamol",
  "Amoxicillin",
  "Vitamin C",
  "Ibuprofen",
  "Omeprazole"
]

const checkups = ref(0)

function removeCheckup() {
  if (checkups.value > 0) {
    checkups.value--
  }
}
</script>

<style>
.container{
  text-align:center;
  font-family:Arial;
}

ul{
  display:inline-block;
  text-align:left;
}

.green{
  color:green;
}

.red{
  color:red;
}

button{
  margin:5px;
  padding:8px 15px;
}
</style>
<template>
  <div class="container">
    <h1>Hospital Patient Monitoring System</h1>

    <!-- Image -->
    <img
      src="./assets/hospital.jpg"
      alt="Hospital"
      width="350"
    />

    <!-- Patient Profile -->
    <PatientProfile
      :patientName="patientName"
      :patientId="patientId"
      :room="room"
      :doctor="doctor"
    />

    <!-- Status -->
    <h2>Patient Status</h2>

    <p :class="status ? 'green' : 'red'">
      {{ status ? "Admitted" : "Discharged" }}
    </p>

    <!-- Counter -->
    <h2>Checkups: {{ checkups }}</h2>

    <button @click="addCheckup">
      Add Checkup
    </button>

    <button @click="removeCheckup">
      Remove Checkup
    </button>

    <!-- Medicine List -->
    <MedicineList :medicines="medicines" />

    <!-- Classification -->
    <h2>
      Classification:
      {{ medicines.length >= 5 ? "Stable" : "Critical" }}
    </h2>
  </div>
</template>

<script setup>
import { ref } from "vue"
import PatientProfile from "./components/PatientProfile.vue"
import MedicineList from "./components/MedicineList.vue"

const patientName = ref("Juan Dela Cruz")
const patientId = ref("P1001")
const room = ref("Room 205")
const doctor = ref("Dr. Santos")

const status = ref(true)

const checkups = ref(0)

const medicines = ref([
  "Paracetamol",
  "Amoxicillin",
  "Vitamin C",
  "Ibuprofen",
  "Metformin"
])

function addCheckup() {
  checkups.value++
}

function removeCheckup() {
  if (checkups.value > 0) {
    checkups.value--
  }
}
</script>

<style>
.container {
  font-family: Arial;
  padding: 20px;
}

button {
  margin: 5px;
  padding: 8px 15px;
}

.green {
  color: green;
  font-weight: bold;
}

.red {
  color: red;
  font-weight: bold;
}

img {
  margin-bottom: 20px;
}
</style>
<template>
  <div class="container">

    <h1>Hospital Patient Monitoring System</h1>

    <img
      src="./assets/hospital.jpg"
      alt="Hospital"
      width="300"
    />

    <PatientProfile
      :patientName="patientName"
      :patientId="patientId"
      :room="room"
      :doctor="doctor"
    />

    <h2>
      Patient Status:
      <span :class="status ? 'green' : 'red'">
        {{ status ? "Admitted" : "Discharged" }}
      </span>
    </h2>

    <h2>Checkups: {{ checkups }}</h2>

    <button @click="addCheckup">
      Add Checkup
    </button>

    <button @click="removeCheckup">
      Remove Checkup
    </button>

    <MedicineList
      :medicines="medicines"
    />

    <h2>
      Classification:
      {{ medicines.length >= 5 ? "Stable" : "Critical" }}
    </h2>

  </div>
</template>

<script setup>
import { ref } from "vue"

import PatientProfile from "./components/PatientProfile.vue"
import MedicineList from "./components/MedicineList.vue"

const patientName = ref("Juan Dela Cruz")
const patientId = ref("P1001")
const room = ref("Room 203")
const doctor = ref("Dr. Santos")

const status = ref(true)

const checkups = ref(0)

const medicines = ref([
  "Paracetamol",
  "Amoxicillin",
  "Ibuprofen",
  "Vitamin C",
  "Omeprazole"
])

function addCheckup() {
  checkups.value++
}

function removeCheckup() {
  if (checkups.value > 0) {
    checkups.value--
  }
}
</script>

<style>
.container{
  text-align:center;
  font-family:Arial;
}

button{
  margin:10px;
  padding:10px 20px;
}

.green{
  color:green;
}

.red{
  color:red;
}

ul{
  list-style:disc;
  display:inline-block;
  text-align:left;
}
</style>
