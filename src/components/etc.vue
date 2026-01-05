<template>
  <section class="section-three">
    <h2 class="section-three-title">Thank you</h2>
  </section>
</template>

<script>
export default {
  name: 'SectionThree'
};
</script>

<style lang="scss" scoped>
.section-three {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10%;
  background: rgba(0, 0, 0, 0.15);
}

.section-three-title {
  font-size: 5rem;
  font-family: var(--font-display);
  font-style: italic;
  text-align: center;
}

@media (max-width: 991px) {
  .section-three-title {
    font-size: 4rem;
  }
}

@media (max-width: 767px) {
  .section-three-title {
    font-size: 3rem;
  }
}

@media (max-width: 479px) {
  .section-three-title {
    font-size: 2rem;
  }
}
</style>