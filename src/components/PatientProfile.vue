<template>
  <div>
    <h2>Patient Profile</h2>

    <p><strong>Patient Name:</strong> {{ patientName }}</p>
    <p><strong>Patient ID:</strong> {{ patientId }}</p>
    <p><strong>Room:</strong> {{ room }}</p>
    <p><strong>Doctor:</strong> {{ doctor }}</p>
  </div>
</template>

<script setup>
defineProps({
  patientName: String,
  patientId: String,
  room: String,
  doctor: String
})
</script>
