<template>
  <div class="menu-page py-5">
    <div class="container">
      <!-- Menu Header -->
      <div class="text-center mb-5">
        <h1 class="page-title">Our Menu</h1>
        <p class="page-subtitle">Curated with passion, forged in fire.</p>
      </div>

      <!-- Category Navigation -->
      <div class="category-nav d-flex justify-content-center flex-wrap mb-5">
        <button 
          v-for="category in categories" 
          :key="category"
          @click="activeCategory = category"
          class="category-btn"
          :class="{ 'active': activeCategory === category }"
        >
          {{ category }}
        </button>
      </div>

      <!-- The Menu Board -->
      <div class="row">
        <div class="col-lg-8 mx-auto">
          <div class="menu-board shadow-lg">
            <div class="menu-board-inner">
              
              <h2 class="category-title text-center mb-4">{{ activeCategory }}</h2>
              <div class="title-divider mb-5"></div>

              <!-- Menu Items Loop -->
              <transition-group name="fade" tag="div" class="menu-items-container">
                <div 
                  v-for="item in filteredMenu" 
                  :key="item.name" 
                  class="menu-item mb-4"
                >
                  <div class="d-flex justify-content-between align-items-end mb-1">
                    <h3 class="item-name m-0">{{ item.name }}</h3>
                    <div class="dotted-leader"></div>
                    <span class="item-price">RM {{ item.price }}</span>
                  </div>
                  <p class="item-desc text-muted m-0">{{ item.description }}</p>
                </div>
              </transition-group>

            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Define categories
const categories = ['Starters', 'Prime Cuts', 'Sides', 'Desserts', 'Libations']
const activeCategory = ref('Prime Cuts')

// Full Menu Data adjusted for MYR and local high-end dining
const allMenuItems = ref([
  // Starters
  { category: 'Starters', name: 'Roasted Bone Marrow', description: 'Toasted sourdough, parsley salad, smoked sea salt, garlic confit.', price: '45' },
  { category: 'Starters', name: 'Wagyu Beef Carpaccio', description: 'Thinly sliced Wagyu, truffle oil, shaved parmesan, crispy capers.', price: '55' },
  { category: 'Starters', name: 'Charred Spanish Octopus', description: 'Romesco sauce, fingerling potatoes, chorizo oil, micro greens.', price: '65' },
  { category: 'Starters', name: 'Smoked Heirloom Tomato', description: 'Burrata, aged balsamic glaze, basil oil, smoked sea salt.', price: '35' },

  // Prime Cuts
  { category: 'Prime Cuts', name: 'The Ville Tomahawk', description: '1.2kg bone-in ribeye, carved tableside. Perfect for sharing.', price: '380' },
  { category: 'Prime Cuts', name: 'Center-Cut Filet Mignon', description: '250g tenderloin, charcoal-seared, roasted garlic herb butter.', price: '160' },
  { category: 'Prime Cuts', name: 'Dry-Aged NY Strip', description: '350g Prime strip, 30-day dry-aged, cracked black pepper crust.', price: '180' },
  { category: 'Prime Cuts', name: 'Australian Rack of Lamb', description: 'Wood-fired, pistachio crust, mint chimichurri, pomegranate reduction.', price: '145' },
  { category: 'Prime Cuts', name: 'Smoked Duck Breast', description: 'Cherry wood smoked, duck fat potatoes, dark cherry jus.', price: '85' },

  // Sides
  { category: 'Sides', name: 'Truffle Mac & Cheese', description: 'Gruyère, aged cheddar, black truffle shavings, toasted panko.', price: '35' },
  { category: 'Sides', name: 'Charred Asparagus', description: 'Lemon zest, shaved parmesan, cured egg yolk.', price: '25' },
  { category: 'Sides', name: 'Pommes Purée', description: 'Silky smooth whipped potatoes, cultured butter, chives.', price: '22' },
  { category: 'Sides', name: 'Wild Mushrooms', description: 'Pan-roasted exotic mushrooms, garlic, thyme, white wine.', price: '28' },

  // Desserts
  { category: 'Desserts', name: 'Burnt Basque Cheesecake', description: 'Caramelized top, creamy center, mixed berry compote.', price: '28' },
  { category: 'Desserts', name: 'Smoked Dark Chocolate Tart', description: 'Premium dark chocolate, sea salt flakes, vanilla bean ice cream.', price: '32' },
  { category: 'Desserts', name: 'Vanilla Crème Brûlée', description: 'Madagascar vanilla, caramelized sugar crust, fresh raspberries.', price: '25' },

  // Libations
  { category: 'Libations', name: 'The Ville Old Fashioned', description: 'Smoked hickory bourbon, angostura bitters, orange peel, luxardo cherry.', price: '45' },
  { category: 'Libations', name: 'Crimson Velvet', description: 'Cabernet sauvignon, blackberry reduction, thyme, splash of prosecco.', price: '42' },
  { category: 'Libations', name: 'Charred Pineapple Margarita', description: 'Mezcal, agave, fresh lime, charred pineapple purée, smoked salt rim.', price: '45' }
])

// Filter items based on selected category
const filteredMenu = computed(() => {
  return allMenuItems.value.filter(item => item.category === activeCategory.value)
})
</script>

<style scoped>
/* Theme Variables */
.menu-page {
  --deep-red: #8B0000; 
  --cream: #e9d8be;
  --dark-charcoal: #222222;
  
  background-color: var(--cream);
  min-height: 100vh;
  font-family: 'Lora', serif;
  color: var(--dark-charcoal);
  padding-bottom: 4rem;
}

/* Typography */
.page-title {
  font-family: 'Great Vibes', cursive;
  font-size: 5rem;
  color: var(--deep-red);
  text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
  margin-bottom: 0;
}

.page-subtitle {
  font-size: 1.1rem;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--dark-charcoal);
  font-style: italic;
  margin-top: -10px;
}

/* Category Buttons */
.category-btn {
  background: transparent;
  border: none;
  color: var(--dark-charcoal);
  font-size: 1.1rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 2px;
  padding: 10px 20px;
  margin: 5px;
  position: relative;
  transition: color 0.3s ease;
}

.category-btn::after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: 0;
  left: 50%;
  background-color: var(--deep-red);
  transition: all 0.3s ease;
  transform: translateX(-50%);
}

.category-btn:hover {
  color: var(--deep-red);
}

.category-btn.active {
  color: var(--deep-red);
}

.category-btn.active::after {
  width: 80%;
}

/* Menu Board Container */
.menu-board {
  background-color: #f7efe3;
  padding: 15px;
  border-radius: 4px;
}

/* The double-border elegant effect */
.menu-board-inner {
  border: 2px solid var(--dark-charcoal);
  outline: 1px solid var(--dark-charcoal);
  outline-offset: -6px;
  padding: 3rem 4rem;
  min-height: 500px;
}

.category-title {
  font-family: 'Great Vibes', cursive;
  font-size: 3.5rem;
  color: var(--dark-charcoal);
  margin: 0;
}

.title-divider {
  width: 60px;
  height: 3px;
  background-color: var(--deep-red);
  margin: 0 auto;
}

/* Menu Items Layout */
.menu-item {
  position: relative;
}

.item-name {
  font-family: 'Lora', serif;
  font-size: 1.4rem;
  font-weight: 600;
  color: var(--dark-charcoal);
  text-transform: uppercase;
  letter-spacing: 1px;
  background-color: #f7efe3;
  padding-right: 10px;
  z-index: 2;
}

/* Creates the elegant dotted line between name and price */
.dotted-leader {
  flex-grow: 1;
  border-bottom: 2px dotted #aaa;
  margin: 0 10px 6px 10px;
  position: relative;
  z-index: 1;
}

.item-price {
  font-family: 'Lora', serif;
  font-size: 1.4rem;
  font-weight: bold;
  color: var(--deep-red);
  background-color: #f7efe3;
  padding-left: 10px;
  z-index: 2;
}

.item-desc {
  font-size: 1rem;
  font-style: italic;
  padding-right: 40px;
  color: #555 !important;
}

/* Vue Transitions for Smooth Category Switching */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Mobile Adjustments */
@media (max-width: 768px) {
  .menu-board-inner {
    padding: 2rem 1.5rem;
  }
  .item-name {
    font-size: 1.1rem;
  }
  .item-price {
    font-size: 1.1rem;
  }
  .item-desc {
    font-size: 0.9rem;
    padding-right: 0;
  }
}
</style>