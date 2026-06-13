<template>
  <div class="home-page">
    <!-- Hero Section -->
    <section class="hero d-flex align-items-center justify-content-center text-center">
      <div class="hero-content">
        <h1 class="display-2 fw-bold title-text">The Ville</h1>
        <p class="lead subtitle-text">Prime Cuts. Masterful Fire. Unforgettable Elegance.</p>
        <RouterLink to="/reservation" class="btn custom-btn mt-4">Book Your Table</RouterLink>
      </div>
    </section>

    <!-- Introduction Section -->
    <section class="intro-section container py-5 mt-4 mb-5">
      <div class="row">
        <div class="col-md-8 mx-auto text-center">
          <h2 class="section-title">The Art of the Grill</h2>
          <p class="section-text mt-3">
            At The Ville, we believe that cooking over an open flame is both a primal art and a refined science. 
            Sourcing only the finest, ethically raised prime cuts, our master grillers craft 
            dishes that perfectly balance rugged smokiness with culinary elegance. 
          </p>
          <p class="section-text">
            Experience the warmth of our charcoal hearth and the boldness of our deep red wine selection.
          </p>
          <RouterLink to="/about" class="btn custom-outline-btn mt-4">Discover Our Story</RouterLink>
        </div>
      </div>
    </section>

    <!-- Location, Hours & Contact Section -->
    <section class="info-section mt-5">
      <div class="container">
        <div class="row py-5 gx-5 text-center text-md-start">
          
          <!-- Brand Column -->
          <div class="col-md-4 mb-5 mb-md-0 text-center">
            <h2 class="info-brand">The Ville</h2>
            <p class="info-tagline">Prime Cuts. Masterful Fire.</p>
          </div>

          <!-- Hours Column -->
          <div class="col-md-4 mb-5 mb-md-0">
            <h4 class="info-heading">Opening Hours</h4>
            <ul class="list-unstyled info-text">
              <li><strong>Mon - Thu:</strong> 5:00 PM - 11:00 PM</li>
              <li><strong>Fri - Sun:</strong> 4:00 PM - 12:00 AM</li>
            </ul>
          </div>

          <!-- Contact Column -->
          <div class="col-md-4 text-md-end">
            <h4 class="info-heading">Contact Us</h4>
            <ul class="list-unstyled info-text">
              <li class="mb-3">
                <a href="https://wa.me/601123242705" target="_blank" class="info-link">
                  📞 +60 11-2324 2705 (WhatsApp)
                </a>
              </li>
              <li>
                <a href="mailto:kupamagorimbo@gmail.com" class="info-link">
                  ✉️ kupamagorimbo@gmail.com
                </a>
              </li>
            </ul>
          </div>

        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Lora:ital,wght@0,400;0,600;1,400&display=swap');

.home-page {
  --deep-red: #8B0000; 
  --cream: #e9d8be; 
  --dark-charcoal: #222222;
  
  background-color: var(--cream);
  color: var(--dark-charcoal);
  min-height: 100vh;
  font-family: 'Lora', serif;
}

/* Hero Section */
.hero {
  background-color: var(--dark-charcoal);
  height: 75vh;
  background-image: linear-gradient(rgba(34, 34, 34, 0.85), rgba(34, 34, 34, 0.6)), url('https://images.unsplash.com/photo-1555939594-58d7cb561ad1?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
  background-size: cover;
  background-position: center;
  padding: 2rem;
}

.title-text {
  font-family: 'Great Vibes', cursive;
  color: var(--cream);
  font-size: clamp(5rem, 12vw, 9rem); 
  font-weight: 400;
  margin-bottom: 0.5rem;
  line-height: 1.2;
  text-shadow: 3px 3px 10px rgba(0, 0, 0, 0.8);
}

.subtitle-text {
  color: var(--cream);
  font-style: italic;
  letter-spacing: 2px;
  opacity: 0.9;
  font-size: 1.2rem;
  text-transform: uppercase;
}

/* Buttons */
.custom-btn {
  background-color: var(--deep-red);
  color: var(--cream);
  border: 2px solid var(--deep-red);
  border-radius: 0; 
  padding: 15px 40px;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 2px;
  transition: all 0.3s ease;
  margin-top: 1rem;
  font-family: 'Lora', serif;
}

.custom-btn:hover {
  background-color: transparent;
  color: var(--cream);
  border-color: var(--cream);
}

.custom-outline-btn {
  color: var(--dark-charcoal);
  border: 2px solid var(--dark-charcoal);
  border-radius: 0;
  padding: 10px 25px;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 1px;
  transition: all 0.3s ease;
  font-family: 'Lora', serif;
}

.custom-outline-btn:hover {
  background-color: var(--dark-charcoal);
  color: var(--cream);
}

/* Intro Section */
.section-title {
  color: var(--deep-red);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 2.5rem;
}

.section-text {
  line-height: 1.9;
  font-size: 1.2rem;
  color: #444;
}

/* Info Section at Bottom */
.info-section {
  background-color: var(--dark-charcoal);
  color: var(--cream);
  border-top: 4px solid var(--deep-red);
}

.info-brand {
  font-family: 'Great Vibes', cursive;
  font-size: 3.5rem;
  color: var(--deep-red);
  margin-bottom: 0;
}

.info-tagline {
  font-style: italic;
  letter-spacing: 1px;
  opacity: 0.8;
  color: var(--cream);
}

.info-heading {
  font-size: 1.2rem;
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-bottom: 20px;
  color: var(--cream);
}

.info-text li {
  margin-bottom: 10px;
  color: #ccc;
  font-size: 1.1rem;
}

.info-link {
  color: #ccc;
  text-decoration: none;
  transition: color 0.3s ease;
}

.info-link:hover {
  color: var(--deep-red);
}
</style>