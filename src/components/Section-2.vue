<template>
  <div>
    <section class="section-scroll" ref="scrollSection">
      <div class="scroll-sticky">
        <div class="scroll-progress" ref="scrollProgress"></div>

        <div class="scroll-bg-list">
          <div
            v-for="(item, index) in scrollItems"
            :key="'bg-' + index"
            class="scroll-bg-item"
            :class="{ active: scrollActiveIndex === index }"
          >
            <div class="scroll-bg-overflow" :ref="el => bgOverflowRefs[index] = el">
              <img
                :src="item.image"
                class="scroll-bg-img"
                :ref="el => bgImgRefs[index] = el"
              />
            </div>
          </div>
        </div>

        <div class="scroll-content">
          <div class="scroll-counter">
            {{ scrollActiveIndex + 1 }} — {{ scrollItems.length }}
          </div>

          <div class="scroll-title-wrap">
            <div class="scroll-title" ref="scrollTitle">
              {{ scrollItems[scrollActiveIndex].name }}
            </div>
          </div>

          <button class="btn-learn">Learn More</button>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
  import { gsap } from 'gsap'
  import { ScrollTrigger } from 'gsap/ScrollTrigger'
  
  import img1 from '@/assets/images/img1.jpg'
  import img2 from '@/assets/images/img2.jpg'
  import img3 from '@/assets/images/img3.jpg'
  
  gsap.registerPlugin(ScrollTrigger)
  
  export default {
    name: 'SectionTwo',
  
    data() {
      return {
        scrollActiveIndex: 0,
        scrollItems: [
          { name: 'plan', image: img1, active: true, scale:0.0 },
          { name: 'design', image: img2, active: true, scale:0.0 },
          { name: 'build', image: img3, active: true, scale:0.0}
        ],
        bgOverflowRefs: [],
        bgImgRefs: []
      }
    },
  
    mounted() {
      this.$nextTick(() => {
        this.initScrollAnimations()
      })
    },
  
    methods: {
      initScrollAnimations() {
        const section = this.$refs.scrollSection
        const progress = this.$refs.scrollProgress
        const totalItems = this.scrollItems.length
  
        // Animasi progress bar
        gsap.to(progress, {
          width: '100%',
          ease: 'none',
          scrollTrigger: {
            trigger: section,
            start: 'top top',
            end: 'bottom bottom',
            scrub: true
          }
        })
  
        // Animasi scale gambar untuk setiap item
        this.scrollItems.forEach((item, index) => {
          const img = this.bgImgRefs[index]
          if (img) {
            gsap.fromTo(
              img,
              { scale: 0.0 },
              {
                scale: 1.5,
                ease: 'none',
                scrollTrigger: {
                  trigger: section,
                  start: 'top top',
                  end: 'bottom bottom',
                  scrub: true,
                  onUpdate: (self) => {
                    const itemProgress = (self.progress * totalItems) - index
                    const clampedProgress = Math.max(0, Math.min(1, itemProgress))
                    const scale = 0.0 + (clampedProgress * 1.5)
                    gsap.set(img, { scale: scale })
                  }
                }
              }
            )
          }
        })
  
        // Update active index
        ScrollTrigger.create({
          trigger: section,
          start: 'top top',
          end: 'bottom bottom',
          onUpdate: (st) => {
            const index = Math.min(
              Math.floor(st.progress * totalItems),
              totalItems - 1
            )
  
            if (index !== this.scrollActiveIndex) {
              this.scrollActiveIndex = index
              this.animateTransition(index)
            }
          }
        })
      },
  
      animateTransition(index) {
        // Animasi title
        if (this.$refs.scrollTitle) {
          gsap.fromTo(
            this.$refs.scrollTitle,
            { y: 50, opacity: 0 },
            { y: 0, opacity: 1, duration: 0.6, ease: 'power2.out' }
          )
        }
  
        // Animasi overflow container
        const overflow = this.bgOverflowRefs[index]
        if (overflow) {
          gsap.fromTo(
            overflow,
            { scale: 0 },
            { scale: 1, duration: 0.8, ease: 'power2.out' }
          )
        }
      }
    }
  }
  </script>

<style lang="scss" scoped>
.section-scroll {
  position: relative;
  height: 300vh;
}

.scroll-sticky {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.scroll-progress {
  position: absolute;
  top: 0;
  left: 0;
  height: 5px;
  background: var(--primary-lime);
  width: 0%;
  z-index: 10;
}

.scroll-content {
  text-align: center;
  z-index: 2;
}

.scroll-title-wrap {
  overflow: hidden;
  height: 12rem;
  margin-bottom: 2rem;
}

.scroll-title {
  font-size: 11rem;
  font-family: var(--font-display);
  line-height: 0.9;
  letter-spacing: -0.05em;
  font-style: italic;
}

.scroll-counter {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.btn-learn {
  padding: 0.8rem 2rem;
  border: 1.5px solid var(--primary-lime);
  border-radius: 100px;
  background: transparent;
  color: var(--primary-lime);
  cursor: pointer;
  transition: 0.3s;

  &:hover {
    background: var(--primary-lime);
    color: var(--bg-dark);
  }
}

.scroll-bg-list {
  position: absolute;
  inset: 0;
}

.scroll-bg-item {
  position: absolute;
  inset: 0;
  opacity: 0;

  &.active {
    opacity: 1;
  }
}

.scroll-bg-overflow {
  width: 100%;
  height: 100%;
  overflow: hidden;
  transform: scale(0);
}

.scroll-bg-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scale(2);
}
</style>