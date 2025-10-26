<script setup>
import LoadingBookingItem from '@/components/LoadingBookingItem.vue'
import BookingItem from '@/components/BookingItem.vue'
import useBookings from '@/composables/useBookings.js'
import { onMounted } from 'vue'
import ErrorCard from '@/components/ErrorCard.vue'

const { bookings, loading, error, fetchBookings, cancelBooking } = useBookings()

onMounted(() => {
  fetchBookings()
})
</script>

<template>
  <template v-if="error">
    <ErrorCard :retry="fetchBookings">
      Could not load bookings at the moment. Please try again.
    </ErrorCard>
  </template>
  <template v-else>
    <section class="grid grid-cols-1 gap-4">
      <template v-if="!loading">
        <BookingItem
          v-for="booking in bookings"
          :key="booking.id"
          :event-title="booking.eventTitle"
          :status="booking.status"
          @canceled="cancelBooking(booking.id)"
        />
      </template>
      <template v-else>
        <LoadingBookingItem v-for="i in 4" :key="i" />
      </template>
    </section>
  </template>
</template>
