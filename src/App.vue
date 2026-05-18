<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

const headerScrolled = ref(false);

const handleScroll = () => {
  headerScrolled.value = window.scrollY > 50;
};

const observeFadeElements = () => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
        }
      });
    },
    { threshold: 0.1, rootMargin: "0px 0px -50px 0px" },
  );

  document.querySelectorAll(".fade-in").forEach((el) => {
    observer.observe(el);
  });
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  observeFadeElements();
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <div class="announcement-bar">
    Free shipping on orders over $120 — Handcrafted with care
  </div>

  <header class="header" :class="{ scrolled: headerScrolled }">
    <div class="header-inner">
      <a href="#" class="brand">ROPA</a>
      <nav class="nav-links">
        <a href="#collection">Collection</a>
        <a href="#about">About</a>
        <a href="#categories">Categories</a>
        <a href="#journal">Journal</a>
      </nav>
    </div>
  </header>

  <section class="hero" id="hero">
    <img
      src="https://picsum.photos/id/1027/1920/1080"
      alt="Hero"
      class="hero-bg"
    />
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <p class="hero-label">Handcrafted Clothing</p>
      <h1 class="hero-title">Created slowly.<br />Worn often.</h1>
      <p class="hero-subtitle">
        Each piece is made to order using natural fabrics, designed to become
        more beautiful with time.
      </p>
      <a href="#collection" class="btn-primary">Explore Collection</a>
    </div>
  </section>

  <section class="section featured-products" id="collection">
    <div class="section-contained">
      <div class="section-header-center fade-in">
        <p class="section-label">Most Loved Pieces</p>
        <h2 class="section-title">A selection of our most chosen designs</h2>
        <p class="section-desc">
          Crafted individually with care, made to order just for you.
        </p>
      </div>

      <div class="products-grid">
        <div class="product-card fade-in">
          <div class="product-image-wrapper">
            <img
              src="https://picsum.photos/id/1011/600/800"
              alt="Linen Dress"
            />
            <span class="product-badge">New</span>
          </div>
          <p class="product-category">Dresses</p>
          <h3 class="product-name">The Ava Dress</h3>
          <p class="product-price">$155.00</p>
        </div>

        <div class="product-card fade-in">
          <div class="product-image-wrapper">
            <img
              src="https://picsum.photos/id/1018/600/800"
              alt="Linen Shirt"
            />
            <span class="product-badge">Best Seller</span>
          </div>
          <p class="product-category">Tops</p>
          <h3 class="product-name">The Milo Shirt</h3>
          <p class="product-price">$98.00</p>
        </div>

        <div class="product-card fade-in">
          <div class="product-image-wrapper">
            <img
              src="https://picsum.photos/id/1015/600/800"
              alt="Linen Pants"
            />
          </div>
          <p class="product-category">Pants</p>
          <h3 class="product-name">The Leo Trousers</h3>
          <p class="product-price">$120.00</p>
        </div>

        <div class="product-card fade-in">
          <div class="product-image-wrapper">
            <img
              src="https://picsum.photos/id/1019/600/800"
              alt="Linen Jacket"
            />
            <span class="product-badge">Limited</span>
          </div>
          <p class="product-category">Outerwear</p>
          <h3 class="product-name">The Clara Coat</h3>
          <p class="product-price">$245.00</p>
        </div>
      </div>
    </div>
  </section>

  <section class="section approach-section" id="about">
    <div class="section-contained">
      <div class="approach-grid">
        <div class="approach-image fade-in">
          <img
            src="https://picsum.photos/id/1043/800/1067"
            alt="Our approach"
          />
        </div>
        <div class="approach-content fade-in">
          <p class="section-label">Our Approach</p>
          <h2 class="section-title">Made only when you order.</h2>
          <p class="section-desc">
            We don't produce in bulk or follow seasonal cycles. Each piece is
            crafted individually — allowing us to focus on quality, reduce
            waste, and create something that truly belongs to you.
          </p>
          <p class="section-desc">
            It's a slower process, but a more thoughtful one. Every stitch is
            intentional, every fabric chosen with purpose.
          </p>
          <a href="#collection" class="btn-secondary">Learn More</a>
        </div>
      </div>
    </div>
  </section>

  <section class="section categories-section" id="categories">
    <div class="section-contained">
      <div class="section-header-center fade-in">
        <p class="section-label">Shop by Category</p>
        <h2 class="section-title">Clothing to live in.</h2>
      </div>

      <div class="categories-grid">
        <div class="category-card fade-in">
          <img src="https://picsum.photos/id/1001/600/800" alt="Women" />
          <div class="category-overlay">
            <h3 class="category-name">Women</h3>
            <span class="category-link">Shop Now →</span>
          </div>
        </div>
        <div class="category-card fade-in">
          <img src="https://picsum.photos/id/1003/600/800" alt="Men" />
          <div class="category-overlay">
            <h3 class="category-name">Men</h3>
            <span class="category-link">Shop Now →</span>
          </div>
        </div>
        <div class="category-card fade-in">
          <img src="https://picsum.photos/id/1005/600/800" alt="Kids" />
          <div class="category-overlay">
            <h3 class="category-name">Kids</h3>
            <span class="category-link">Shop Now →</span>
          </div>
        </div>
        <div class="category-card fade-in">
          <img src="https://picsum.photos/id/1009/600/800" alt="Accessories" />
          <div class="category-overlay">
            <h3 class="category-name">Accessories</h3>
            <span class="category-link">Shop Now →</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="section personalization-section" id="journal">
    <div class="section-contained">
      <div class="personalization-grid">
        <div class="personalization-content fade-in">
          <p class="section-label">Personalization</p>
          <h2 class="section-title">Add something that's yours.</h2>
          <p class="section-desc">
            Choose to personalize your piece with delicate handmade embroidery —
            initials, symbols, or meaningful details. A subtle way to make
            something already special, truly your own.
          </p>
          <a href="#collection" class="btn-secondary"
            >Explore Personalization</a
          >
        </div>
        <div class="personalization-image fade-in">
          <img
            src="https://picsum.photos/id/1040/800/1200"
            alt="Personalization"
          />
        </div>
      </div>
    </div>
  </section>

  <section class="section features-section">
    <div class="section-contained">
      <div class="section-header-center fade-in">
        <p class="section-label">Natural by Design</p>
        <h2 class="section-title">The beauty of natural linen.</h2>
      </div>

      <div class="features-grid">
        <div class="feature-item fade-in">
          <div class="feature-icon">
            <svg
              width="28"
              height="28"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
            >
              <path
                d="M12 3c-1.2 0-2.4.6-3 1.7A3.6 3.6 0 005.4 3C3.5 3 2 4.5 2 6.4c0 3.8 5 8.1 9.3 11.4a1 1 0 001.4 0C17 14.5 22 10.2 22 6.4 22 4.5 20.5 3 18.6 3c-1.2 0-2.4.6-3.6 1.7A3.6 3.6 0 0012 3z"
              />
            </svg>
          </div>
          <h3 class="feature-title">Pure Natural Fabric</h3>
          <p class="feature-desc">
            Made from high-quality linen — breathable, durable, and gentle on
            the skin. Sourced from the finest mills.
          </p>
        </div>

        <div class="feature-item fade-in">
          <div class="feature-icon">
            <svg
              width="28"
              height="28"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
            >
              <path
                d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"
              />
            </svg>
          </div>
          <h3 class="feature-title">Crafted by Hand</h3>
          <p class="feature-desc">
            Each piece is made individually, with attention to detail at every
            step. No shortcuts, no compromises.
          </p>
        </div>

        <div class="feature-item fade-in">
          <div class="feature-icon">
            <svg
              width="28"
              height="28"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
            >
              <circle cx="12" cy="12" r="10" />
              <path d="M12 6v6l4 2" />
            </svg>
          </div>
          <h3 class="feature-title">Designed to Last</h3>
          <p class="feature-desc">
            Timeless silhouettes that you'll wear and love for years. Clothing
            that grows more beautiful with age.
          </p>
        </div>
      </div>
    </div>
  </section>

  <section class="testimonial-section">
    <div class="fade-in">
      <blockquote class="testimonial-quote">
        "Beautiful quality and perfect fit. The linen is incredibly soft and you
        can feel the care in every detail. This is what clothing should be."
      </blockquote>
      <p class="testimonial-author">— Sophia, New York</p>
    </div>
  </section>

  <section class="press-section">
    <div class="fade-in">
      <p class="section-label" style="margin-bottom: 30px">As Featured In</p>
      <div class="press-logos">
        <span class="press-logo">VOGUE</span>
        <span class="press-logo">ELLE</span>
        <span class="press-logo">MILK</span>
        <span class="press-logo">LUNA</span>
        <span class="press-logo">MOLLIE</span>
      </div>
    </div>
  </section>

  <section class="newsletter-section">
    <div class="fade-in">
      <p class="section-label">Stay Connected</p>
      <h2 class="section-title">Join the Ropa community</h2>
      <p class="section-desc">
        Be the first to know about new arrivals, behind-the-scenes stories, and
        exclusive offers.
      </p>
      <form class="newsletter-form" @submit.prevent>
        <input
          type="email"
          class="newsletter-input"
          placeholder="Your email address"
        />
        <button type="submit" class="newsletter-btn">Subscribe</button>
      </form>
    </div>
  </section>

  <footer class="footer">
    <div class="footer-inner">
      <div>
        <p class="footer-brand">ROPA</p>
        <p class="footer-desc">
          Handcrafted clothing made from natural fabrics. Each piece is made to
          order, designed to last a lifetime.
        </p>
      </div>
      <div>
        <h4 class="footer-heading">Client Services</h4>
        <div class="footer-links">
          <a href="#hero">Contact</a>
          <a href="#hero">Shipping & Handling</a>
          <a href="#hero">Returns & Exchanges</a>
          <a href="#hero">Size Guide</a>
        </div>
      </div>
      <div>
        <h4 class="footer-heading">About Us</h4>
        <div class="footer-links">
          <a href="#about">Our Story</a>
          <a href="#about">Our Commitment</a>
          <a href="#hero">Sustainability</a>
          <a href="#hero">Careers</a>
        </div>
      </div>
      <div>
        <h4 class="footer-heading">Follow Along</h4>
        <div class="footer-links">
          <a href="#hero">Instagram</a>
          <a href="#hero">Pinterest</a>
          <a href="#hero">Facebook</a>
          <a href="#hero">TikTok</a>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <p class="footer-copyright">&copy; 2026 Joshua Gnzls</p>
      <div class="footer-social">
        <a href="#hero" aria-label="Instagram">
          <svg
            width="16"
            height="16"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
          >
            <rect x="2" y="2" width="20" height="20" rx="5" />
            <circle cx="12" cy="12" r="5" />
            <circle
              cx="17.5"
              cy="6.5"
              r="1.5"
              fill="currentColor"
              stroke="none"
            />
          </svg>
        </a>
        <a href="#hero" aria-label="Pinterest">
          <svg
            width="16"
            height="16"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
          >
            <circle cx="12" cy="12" r="10" />
            <path
              d="M8 21c1-3 1.5-5 2-7 .5-2-.5-3.5 1-5s4-.5 4 1.5-2 4-2.5 5.5.5 2.5 2 2.5 3-2 3-4.5c0-3.5-3-5-6-5-4 0-6.5 3-6.5 6 0 1 .5 2 1 2.5"
            />
          </svg>
        </a>
        <a href="#hero" aria-label="Facebook">
          <svg
            width="16"
            height="16"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
          >
            <path
              d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"
            />
          </svg>
        </a>
      </div>
    </div>
  </footer>
</template>
