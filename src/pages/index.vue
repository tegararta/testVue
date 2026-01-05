<template>
  <div class="page-wrapper">
    <!-- <Header :current-section="currentSection" :active-tab-index="section1ActiveTab" /> -->
    <Section1 :current-section="currentSection" @tab-change="updateSection1Tab" />
    <Section2 @section-change="updateSection" />
    <etc />
  </div>
</template>

<script>
// import Header from '@/components/Header.vue';
import Section1 from '@/components/Section-1.vue';
import Section2 from '@/components/Section-2.vue';
import etc from '@/components/etc.vue';

export default {
  name: 'IndexPage',
  components: {
    Section1,
    Section2,
    etc
  },
  data: function() {
    return {
      currentSection: 1,
      section1ActiveTab: 0
    };
  },
  methods: {
    updateSection: function(section) {
      this.currentSection = section;
    },
    updateSection1Tab: function(tabIndex) {
      this.section1ActiveTab = tabIndex;
    },
    initSectionTracking: function() {
      var self = this;
      var sections = document.querySelectorAll('section');
      
      var observer = new IntersectionObserver(function(entries) {
        entries.forEach(function(entry) {
          if (entry.isIntersecting) {
            var index = Array.from(sections).indexOf(entry.target);
            self.currentSection = index + 1;
          }
        });
      }, {
        threshold: 0.5
      });
      
      sections.forEach(function(section) {
        observer.observe(section);
      });
    }
  },
  mounted: function() {
    this.initSectionTracking();
  }
};
</script>

<style lang="scss" scoped>
.page-wrapper {
  position: relative;
  overflow: visible;
  width: 100%;
}
</style>