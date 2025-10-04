# myko2025.github.io
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Site — Home</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="logo"><a href="index.html">MySite</a></h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="services.html">Services</a>
        <a href="portfolio.html">Portfolio</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <h2>Beautiful designs, shipped fast</h2>
      <p>Starter static site built with HTML & CSS — perfect for 5+ landing pages.</p>
      <a class="btn" href="services.html">See Services</a>
    </section>

    <section class="features">
      <article><h3>Fast</h3><p>Static pages load quickly.</p></article>
      <article><h3>Cheap</h3><p>Hosting is free on GitHub Pages.</p></article>
      <article><h3>Simple</h3><p>You can edit via Git or GitHub web UI.</p></article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">© <span id="yr"></span> MySite</div>
  </footer>

  <script>document.getElementById('yr').textContent = new Date().getFullYear();</script>
</body>
</html>

