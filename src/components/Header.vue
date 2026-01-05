<template>
  <header class="header">
    <div class="nav-route">
      <template v-for="(tab, index) in tabs">
        <span 
          :key="'tab-' + index"
          class="tab-name"
          :class="{ active: activeTabIndex === index }"
          @click="onTabClick(index)"
        >
          {{ tab.name }}
        </span>
        <span v-if="index < tabs.length - 1" :key="'sep-' + tab.id" class="separator"> </span>
      </template>
    </div>
    <div class="nav-counter">{{ activeTabIndex + 1 }} / 3</div>
  </header>
</template>

<script>
  export default {
      name: 'HeaderComponent',
      props: {
        activeTabIndex: {
          type: Number,
          default: 0
        },
        tabs: {
          type: Array,
          required: true,
          default: function() {
            return [];
          }
        }
      },
      methods: {
        onTabClick: function(index) {
          this.$emit('change-tab', index);
        }
      }
  };
</script>

<style lang="scss" scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 2rem 5%;
  z-index: 1000;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tab-name {
  cursor: pointer;
  user-select: none;
}


.nav-route {
  font-size: 2.5rem;
  font-style: italic;
  letter-spacing: -0.02em;
  color: var(--primary-lime);
  display: flex;
  gap: 0.5rem;
}

.tab-name {
  opacity: 0.3;
  transition: opacity 0.6s ease;
  position: relative;

  &.active {
    opacity: 1;
  }

  &::after {
    content: '';
    position: absolute;
    bottom: -0.3rem;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-lime);
    transition: width 0.3s ease;
  }

  &.active::after {
    width: 100%;
  }
}

.separator {
  margin: 0 0.3rem;
}

.nav-counter {
  font-size: 2rem;
  opacity: 0.8;
  font-family: var(--font-body);
  color: var(--primary-lime);
}

@media (max-width: 479px) {
  .header {
    padding: 1.5rem 5%;
  }

  .nav-route {
    font-size: 1.5rem;
  }
}
</style>