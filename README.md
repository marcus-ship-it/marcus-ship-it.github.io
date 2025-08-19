# marcus-ship-it.github.io
TTS Website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Total Truck Solutions</title>
  <style>
    :root {
      --primary: #1e3a8a; /* dark blue */
      --secondary: #374151; /* steel grey */
      --accent: #f59e0b; /* amber/yellow */
      --light: #f3f4f6; /* light grey */
      --dark: #111827; /* near black */
    }
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }
    body {
      background: var(--light);
      color: var(--dark);
      line-height: 1.6;
    }
    header {
      background: var(--primary);
      color: white;
      padding: 1rem 2rem;
      position: sticky;
      top: 0;
      z-index: 1000;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header img {
      height: 50px;
    }
    nav a {
      color: white;
      margin-left: 1rem;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      color: var(--accent);
    }
    .hero {
      background: url('https://images.unsplash.com/photo-1581091870622-9d8d5e6f6dfa?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
      color: white;
      text-align: center;
      padding: 6rem 2rem;
    }
    .hero h2 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
      text-shadow: 2px 2px 6px rgba(0,0,0,0.6);
    }
    .hero p {
      font-size: 1.2rem;
      margin-bottom: 2rem;
    }
    .btn {
      background: var(--accent);
      color: var(--dark);
      padding: 0.8rem 1.5rem;
      border: none;
      border-radius: 6px;
      font-size: 1rem;
      cursor: pointer;
      text-decoration: none;
      font-weight: bold;
    }
    .btn:hover {
      background: #d97706;
    }
    section {
      padding: 4rem 2rem;
      max-width: 1100px;
      margin: auto;
    }
    section h3 {
      font-size: 2rem;
      color: var(--primary);
      margin-bottom: 1rem;
      text-align: center;
    }
    .services ul {
      list-style: none;
      padding: 0;
    }
    .services li {
      background: white;
      margin: 0.5rem 0;
      padding: 1rem;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .contact {
      text-align: center;
    }
    .contact p {
      margin: 0.5rem 0;
      font-size: 1.1rem;
    }
    form {
      background: white;
      padding: 2rem;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      max-width: 600px;
      margin: 2rem auto 0;
      text-align: left;
    }
    form label {
      display: block;
      margin-bottom: 0.5rem;
      font-weight: bold;
    }
    form input, form textarea {
      width: 100%;
      padding: 0.8rem;
      margin-bottom: 1rem;
      border: 1px solid #ccc;
      border-radius: 6px;
    }
    form button {
      background: var(--primary);
      color: white;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 6px;
      font-size: 1rem;
      cursor: pointer;
    }
    form button:hover {
      background: var(--accent);
      color: var(--dark);
    }
    footer {
      background: var(--secondary);
      color: white;
      text-align: center;
      padding: 1rem;
    }
  </style>
</head>
<body>
  <header>
    <img src="logo.png" alt="Total Truck Solutions Logo">
    <nav>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Your Mobile Heavy Diesel Specialists</h2>
    <p>Serving West & North Auckland with expert truck and trailer maintenance</p>
    <a href="tel:0211607479" class="btn">Call Us Now</a>
  </section>

  <section id="services" class="services">
    <h3>Our Services</h3>
    <ul>
      <li>Heavy road transport repairs and maintenance</li>
      <li>Fleet maintenance management</li>
      <li>Pre COF checks</li>
      <li>Earthmoving equipment repairs & maintenance</li>
      <li>Electrical fitouts and repairs</li>
      <li>Breakdown assistance</li>
    </ul>
  </section>

  <section id="contact" class="contact">
    <h3>Contact Us</h3>
    <p><strong>Phone:</strong> <a href="tel:0211607479">021 160 7479</a></p>
    <p><strong>Email:</strong> <a href="mailto:marcus@totaltrucksolutions.co.nz">marcus@totaltrucksolutions.co.nz</a></p>
    <p><strong>Location:</strong> West & North Auckland</p>

    <form action="mailto:marcus@totaltrucksolutions.co.nz" method="post" enctype="text/plain">
      <label for="name">Name</label>
      <input type="text" id="name" name="name" required>

      <label for="email">Email</label>
      <input type="email" id="email" name="email" required>

      <label for="message">Message</label>
      <textarea id="message" name="message" rows="5" required></textarea>

      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 Total Truck Solutions. All rights reserved.</p>
  </footer>
</body>
</html>
