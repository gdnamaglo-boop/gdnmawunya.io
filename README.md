# gdnmawunya.io 
# Premium Real Estate Homepage (HTML)

Below is a premium homepage structure for a modern real estate website. It uses only HTML (you can add your own CSS and JavaScript later).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prime Estates | Luxury Real Estate</title>

    <link rel="stylesheet" href="css/style.css">
    <script src="js/script.js" defer></script>

</head>
<body>

<!-- ================= NAVIGATION ================= -->

<header class="header">

    <div class="container">

        <div class="logo">
            PRIME ESTATES
        </div>

        <nav>

            <a href="#">Home</a>
            <a href="#">Properties</a>
            <a href="#">Agents</a>
            <a href="#">About</a>
            <a href="#">Contact</a>

        </nav>

        <a href="#" class="btn">Book Viewing</a>

    </div>

</header>

<!-- ================= HERO ================= -->

<section class="hero">

    <div class="overlay">

        <div class="hero-content">

            <span class="badge">Luxury Living</span>

            <h1>
                Discover Your
                <br>
                Dream Home
            </h1>

            <p>
                Browse premium villas, apartments,
                penthouses and commercial properties
                in the best locations.
            </p>

            <div class="hero-buttons">

                <a href="#" class="btn">Explore Properties</a>

                <a href="#" class="btn-outline">Contact Agent</a>

            </div>

        </div>

    </div>

</section>

<!-- ================= SEARCH ================= -->

<section class="search-box">

    <div class="container">

        <form>

            <select>
                <option>Buy</option>
                <option>Rent</option>
                <option>Commercial</option>
            </select>

            <input
                type="text"
                placeholder="City or Location">

            <select>

                <option>Property Type</option>
                <option>House</option>
                <option>Apartment</option>
                <option>Villa</option>

            </select>

            <button>
                Search
            </button>

        </form>

    </div>

</section>

<!-- Featured Properties, Why Choose Us, Stats, Agents, Testimonials, CTA, and Footer go here -->

</body>
</html>
```
