
import React from 'react';

const destinations = [
  {
    name: 'Kawah Putih',
    location: 'Ciwidey, Jawa Barat',
    category: 'Alam',
    image: 'https://images.unsplash.com/photo-1511497584788-876760111969?w=900'
  },
  {
    name: 'Raja Ampat',
    location: 'Papua Barat Daya',
    category: 'Bahari',
    image: 'https://images.unsplash.com/photo-1510414842594-a61c69b5ae57?w=900'
  },
  {
    name: 'Gunung Bromo',
    location: 'Jawa Timur',
    category: 'Pegunungan',
    image: 'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=900'
  }
];

export default function App() {
  return (
    <div className="app">
      <header className="navbar">
        <h2>🌏 Nusantara Explore</h2>
        <nav>
          <a href="#home">Home</a>
          <a href="#destinations">Destinations</a>
          <a href="#journey">My Journey</a>
          <a href="#community">Community</a>
        </nav>
        <button className="login">Sign In</button>
      </header>

      <main>
        <section className="hero" id="home">
          <div className="hero-content">
            <span className="eyebrow">EXPLORE THE BEAUTY OF INDONESIA</span>
            <h1>Every Journey<br />Tells a Story.</h1>
            <p>
              Temukan tempat baru, dokumentasikan perjalanan,
              dan bagikan cerita petualanganmu ke seluruh Indonesia.
            </p>
            <a className="explore-button" href="#destinations">
              Start Exploring →
            </a>
          </div>
        </section>

        <section className="destinations" id="destinations">
          <div className="section-heading">
            <div>
              <span className="eyebrow">DISCOVER INDONESIA</span>
              <h2>Explore Destinations</h2>
              <p>Temukan inspirasi perjalanan berikutnya.</p>
            </div>
            <span className="see-all">View all →</span>
          </div>

          <div className="destination-grid">
            {destinations.map((place) => (
              <article className="destination-card" key={place.name}>
                <img src={place.image} alt={place.name} />
                <div className="card-info">
                  <span>{place.category}</span>
                  <h3>{place.name}</h3>
                  <p>📍 {place.location}</p>
                </div>
              </article>
            ))}
          </div>
        </section>

        <section className="journey" id="journey">
          <span className="eyebrow">YOUR ADVENTURE</span>
          <h2>Your Journey Starts Here.</h2>
          <p>Catat destinasi, perjalanan, pengeluaran, dan momen terbaikmu.</p>
        </section>

        <footer id="community">
          <h2>Nusantara Explore</h2>
          <p>Explore Indonesia. Share Your Journey.</p>
          <small>© 2026 Nusantara Explore</small>
        </footer>
      </main>
    </div>
  );
}
