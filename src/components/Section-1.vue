<template>
  <section class="section-overview" ref="overviewSection">
    <HeaderComponent
      :activeTabIndex="activeTabIndex"
      :tabs="tabs"
      @change-tab="onHeaderClick"
    />
    <div class="overview-sticky">
      <div class="overview-progress" ref="overviewProgress"></div>
      
      <div class="overview-content">
        <div class="content-list">
          <div 
            v-for="(tab, index) in tabs"
            :key="'content-' + index"
            class="content-item"
            :class="{ active: activeTabIndex === index }"
            :ref="'contentItem' + index"
          >
            <h2>{{ tab.title }}</h2>
            <p>{{ tab.description }}</p>
          </div>
        </div>
      </div>

      <div class="overview-visual">
        <div 
          v-for="(tab, index) in tabs"
          :key="'img-' + index"
          class="img-item"
          :class="{ active: activeTabIndex === index }"
          :ref="'imgItem' + index"
        >
          <img :src="tab.image" :alt="tab.name" loading="lazy" class="img-item-img">
        </div>
      </div>
    </div>
  </section>
</template>

<script>
  import { gsap } from 'gsap';
  import { ScrollTrigger } from 'gsap/ScrollTrigger';
  import img1 from '@/assets/images/img1.jpg'
  import img2 from '@/assets/images/img2.jpg'
  import img3 from '@/assets/images/img3.jpg'
  import HeaderComponent from '@/components/Header.vue';
  
  gsap.registerPlugin(ScrollTrigger);
  
  export default {
    name: 'SectionOne',
    components: {
      HeaderComponent
    },
    props: {
      currentSection: {
        type: Number,
        default: 1
      }
    },
    data: function() {
      return {
        activeTabIndex: 0,
        tabs: [
          {
            index: 0,
            name: 'plan',
            title: 'The sitemap of the experience',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.',
            image: img1
          },
          {
            index: 1,
            name: 'design',
            title: 'Beautiful interfaces that inspire',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.',
            image: img2
          },
          {
            index: 2,
            name: 'build',
            title: 'Crafting exceptional digital products',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.',
            image: img3
          }
        ]
      };
    },
    mounted: function() {
      var self = this;
      this.$nextTick(function() {
        // Reset semua item terlebih dahulu
        self.tabs.forEach(function(tab, i) {
          // Reset content items
          var contentItem = self.$refs['contentItem' + i];
          if (contentItem && contentItem[0]) {
            gsap.set(contentItem[0], {
              y: 30,
              opacity: 0
            });
          }
  
          // Reset image items
          var imgItem = self.$refs['imgItem' + i];
          if (imgItem && imgItem[0]) {
            gsap.set(imgItem[0], {
              scale: 1,
              opacity: 0
            });
          }
        });
  
        // Set item pertama sebagai aktif
        var firstContentItem = self.$refs['contentItem0'];
        if (firstContentItem && firstContentItem[0]) {
          gsap.set(firstContentItem[0], {
            y: 0,
            opacity: 1
          });
        }
  
        var firstImgItem = self.$refs['imgItem0'];
        if (firstImgItem && firstImgItem[0]) {
          gsap.set(firstImgItem[0], {
            scale: 1,
            opacity: 1
          });
        }
        self.initScrollAnimations();
      });
    },
    beforeDestroy: function() {
      ScrollTrigger.getAll().forEach(trigger => trigger.kill());
    },
    methods: {
      onHeaderClick: function(index) {
        var section = this.$refs.overviewSection;
        if (!section) return;
        
        var totalItems = this.tabs.length;
        var sectionHeight = section.offsetHeight;
        
        var segmentHeight = sectionHeight / totalItems;
 
        var scrollPosition = section.offsetTop + (segmentHeight * index) + (segmentHeight / 2);
        
        console.log('=== HEADER CLICK DEBUG ===');
        console.log('Clicked tab index:', index);
        console.log('Tab name:', this.tabs[index].name);
        console.log('Section height:', sectionHeight);
        console.log('Segment height:', segmentHeight);
        console.log('Target scroll position:', scrollPosition);
        console.log('========================');
        
        window.scrollTo({
          top: scrollPosition,
          behavior: 'smooth'
        });
      },
      initScrollAnimations: function() {
        var self = this;
        var section = this.$refs.overviewSection;
        var totalItems = this.tabs.length;
  
        // Scroll trigger untuk mengubah active tab index
        ScrollTrigger.create({
          trigger: section,
          start: 'top top',
          end: 'bottom bottom',
          onUpdate: function(scrollTrigger) {
            var progress = scrollTrigger.progress;
            var segmentSize = 1 / totalItems;
            var newIndex = Math.min(Math.floor(progress / segmentSize), totalItems - 1);
            newIndex = Math.max(0, newIndex);
            
            // Debug log untuk setiap scroll
            console.log('=== SCROLL DEBUG ===');
            console.log('Scroll progress:', (progress * 100).toFixed(2) + '%');
            console.log('Current scroll position:', window.scrollY);
            console.log('Segment size:', (segmentSize * 100).toFixed(2) + '%');
            console.log('Calculated index:', newIndex);
            console.log('Active tab:', self.tabs[newIndex].name);
            console.log('==================');
            
            if (newIndex !== self.activeTabIndex) {
              var oldIndex = self.activeTabIndex;
              // Tentukan arah scroll: true = maju (ke bawah), false = mundur (ke atas)
              var isScrollingDown = newIndex > oldIndex;
              
              console.log('🔄 TAB CHANGED!');
              console.log('From:', self.tabs[oldIndex].name, '(index ' + oldIndex + ')');
              console.log('To:', self.tabs[newIndex].name, '(index ' + newIndex + ')');
              console.log('Direction:', isScrollingDown ? '⬇️ Down' : '⬆️ Up');
              
              self.activeTabIndex = newIndex;
              self.animateTransition(newIndex, oldIndex, isScrollingDown);
              self.$emit('tab-change', newIndex);
            }
          }
        });
      },
      animateTransition: function(index, oldIndex, isScrollingDown) {
        var self = this;
        
        // Reset item yang sebelumnya aktif
        if (oldIndex !== undefined && oldIndex !== index) {
          // Tentukan arah keluar berdasarkan arah scroll
          var exitY = isScrollingDown ? -30 : 30;
          
          // Animate keluar content item yang lama
          var oldContentItem = this.$refs['contentItem' + oldIndex];
          if (oldContentItem && oldContentItem[0]) {
            gsap.to(oldContentItem[0], {
              y: exitY,
              opacity: 0,
              duration: 0.3,
              ease: 'power2.in'
            });
          }
  
          // Animate keluar image item yang lama
          var oldImgItem = this.$refs['imgItem' + oldIndex];
          if (oldImgItem && oldImgItem[0]) {
            gsap.to(oldImgItem[0], {
              scale: isScrollingDown ? 0.9 : 1.1,
              opacity: 0,
              duration: 0.4,
              ease: 'power2.in'
            });
          }
        }
  
        // Reset semua item yang tidak aktif (untuk memastikan)
        this.tabs.forEach(function(tab, i) {
          if (i !== index) {
            var contentItem = self.$refs['contentItem' + i];
            if (contentItem && contentItem[0]) {
              gsap.set(contentItem[0], {
                opacity: 0
              });
            }
  
            var imgItem = self.$refs['imgItem' + i];
            if (imgItem && imgItem[0]) {
              gsap.set(imgItem[0], {
                opacity: 0
              });
            }
          }
        });
  
        // Tentukan arah masuk berdasarkan arah scroll
        var enterY = isScrollingDown ? 30 : -30;
        var enterScale = isScrollingDown ? 1.1 : 0.9;
  
        // Animate content yang aktif
        var contentItem = this.$refs['contentItem' + index];
        if (contentItem && contentItem[0]) {
          gsap.fromTo(contentItem[0], 
            {
              y: enterY,
              opacity: 0
            },
            {
              y: 0,
              opacity: 1,
              duration: 0.6,
              ease: 'power2.out'
            }
          );
        }
  
        // Animate image yang aktif
        var imgItem = this.$refs['imgItem' + index];
        if (imgItem && imgItem[0]) {
          gsap.fromTo(imgItem[0],
            {
              scale: enterScale,
              opacity: 0
            },
            {
              scale: 1,
              opacity: 1,
              duration: 0.8,
              ease: 'power2.out'
            }
          );
        }
      }
    }
  };
</script>

<style lang="scss" scoped>
.section-overview {
  position: relative;
  height: 300vh;
}

.overview-sticky {
  position: sticky;
  top: 0;
  height: 100vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  overflow: hidden;
}

.overview-progress {
  position: absolute;
  top: 0;
  left: 0;
  height: 5px;
  background: var(--primary-lime);
  width: 0%;
  z-index: 10;
}

.overview-content {
  padding: 8% 6%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
}

.content-list {
  margin-top: 27rem;
  position: relative;
  min-height: 400px;
  display: flex;
  align-items: flex-end;
  padding-bottom: 1rem;
}

.content-item {
  max-width: 27em;
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
  will-change: transform, opacity;

  &.active {
    position: relative;
    pointer-events: auto;
  }

  h2 {
    font-size: 4rem;
    font-family: var(--font-display);
    line-height: 0.9;
    letter-spacing: -0.02em;
    margin-bottom: 1.5rem;
    color: var(--primary-lime);
  }

  p {
    font-size: 1rem;
    line-height: 1.5;
    opacity: 0.9;
    color: var(--primary-lime);
  }
}

.overview-visual {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border-top-left-radius: 3rem;
  border-bottom-left-radius: 3rem;
}

.img-item {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  will-change: transform, opacity;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
}

@media (max-width: 991px) {
  .overview-sticky {
    grid-template-columns: 1fr;
  }

  .overview-visual {
    display: none;
  }

  .content-item h2 {
    font-size: 3rem;
  }
}

@media (max-width: 767px) {
  .overview-content {
    padding: 8% 4%;
  }
}

@media (max-width: 479px) {
  .content-item h2 {
    font-size: 2.5rem;
  }
}
</style>