<template>
  <div class="about-page py-5">
    <div class="container">
      
      <div class="text-center mb-5">
        <h1 class="page-title">Our Story</h1>
        <div class="title-divider mb-4"></div>
      </div>

      <div class="row align-items-center mb-5">
        <div class="col-lg-8 mx-auto text-center bio-content shadow-lg p-5">
          <p class="drop-cap">
            Founded on the belief that fire is the most honest ingredient, The Ville began as a simple homage to the ancient art of the grill. We set out to create a sanctuary where the primal nature of cooking over wood and charcoal meets refined, elegant dining.
          </p>
          <p>
            At The Ville, we source only the highest caliber of ethically raised, premium cuts from trusted local and global purveyors. Our master grillers are artisans of the flame, dedicating themselves to the precise temperatures, wood smoke pairings, and resting times required to unlock the perfect flavor profile of every dish.
          </p>
          <p>
            From the warmth of our charcoal hearth to the depth of our curated wine cellar, every detail at The Ville is designed to offer an unforgettable experience. Welcome to our table.
          </p>
          
          <h3 class="signature mt-4">Sally</h3>
          <p class="text-muted text-uppercase" style="letter-spacing: 2px; font-size: 0.8rem;">Founder & Head of Culinary</p>
        </div>
      </div>

      <div class="text-center mt-5">
        <h2 class="contact-title mb-4">Reach Out Directly</h2>
        <div class="d-flex justify-content-center gap-4 flex-wrap">
          <a href="https://wa.me/601123242705" target="_blank" class="btn custom-btn wa-btn">
            Chat on WhatsApp
          </a>
          <a href="mailto:kupamagorimbo@gmail.com" class="btn custom-btn email-btn">
            Send an Email
          </a>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
/* Theme Variables */
.about-page {
  --deep-red: #8B0000; 
  --cream: #e9d8be;
  --dark-charcoal: #222222;
  
  background-color: var(--cream);
  min-height: 80vh;
  font-family: 'Lora', serif;
  color: var(--dark-charcoal);
}

/* Typography */
.page-title {
  font-family: 'Great Vibes', cursive;
  font-size: 4.5rem;
  color: var(--dark-charcoal);
  margin-bottom: 0;
}

.title-divider {
  width: 80px;
  height: 3px;
  background-color: var(--deep-red);
  margin: 0 auto;
}

/* Bio Content Card */
.bio-content {
  background-color: #f7efe3;
  border: 1px solid rgba(34, 34, 34, 0.1);
  border-top: 5px solid var(--deep-red);
  border-radius: 4px;
}

.bio-content p {
  font-size: 1.15rem;
  line-height: 2;
  color: #444;
  margin-bottom: 1.5rem;
}

/* Elegant Drop Cap for the first paragraph */
.drop-cap::first-letter {
  float: left;
  font-family: 'Great Vibes', cursive;
  font-size: 4.5rem;
  line-height: 0.8;
  padding-top: 4px;
  padding-right: 8px;
  padding-left: 3px;
  color: var(--deep-red);
}

.signature {
  font-family: 'Great Vibes', cursive;
  font-size: 2.5rem;
  color: var(--deep-red);
  margin-bottom: 0;
}

/* Contact Buttons */
.contact-title {
  font-family: 'Lora', serif;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 1.5rem;
}

.custom-btn {
  border-radius: 0;
  padding: 12px 30px;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 1px;
  transition: all 0.3s ease;
  font-family: 'Lora', serif;
}

.wa-btn {
  background-color: #25D366; /* Official WhatsApp Green */
  color: white;
  border: 2px solid #25D366;
}

.wa-btn:hover {
  background-color: transparent;
  color: #25D366;
}

.email-btn {
  background-color: var(--dark-charcoal);
  color: var(--cream);
  border: 2px solid var(--dark-charcoal);
}

.email-btn:hover {
  background-color: transparent;
  color: var(--dark-charcoal);
}
</style>