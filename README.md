# FITZONE Gym Website

A modern, fully responsive website for **FITZONE Gym**, designed to showcase facilities, classes, pricing, and a dynamic gallery of photos and videos. The site features smooth page transitions, a video background, an interactive gallery with filtering, and an Instagram feed integration.

## 🚀 Features

- **Multi‑page layout** – Home, About, Pricing, Gallery, and Contact sections loaded dynamically without page refresh.
- **Video background** – Full‑width autoplay video on the homepage.
- **Image & Video Gallery** – Square grid with Isotope filtering (All / Photos / Videos). Click videos to play/pause; other videos pause automatically.
- **High‑quality media support** – Photos use `srcset` for retina displays; videos are encoded at high bitrate for clarity.
- **Instagram feed** – Placeholder section with a link to the gym’s Instagram profile.
- **Preloader, smooth scroll, and progress button** – Enhanced user experience.
- **Responsive design** – Works on desktops, tablets, and mobile devices.

## 🛠️ Technologies Used

- HTML5, CSS3
- JavaScript (jQuery)
- [Bootstrap 5](https://getbootstrap.com/)
- [Isotope](https://isotope.metafizzy.co/) – for gallery filtering
- [Owl Carousel](https://owlcarousel2.github.io/OwlCarousel2/) – for the homepage slider
- [Magnific Popup](https://dimsemenov.com/plugins/magnific-popup/) – for lightbox (if used)
- [YouTubePopUp](https://github.com/vadimsva/YouTubePopUp) – for video popups
- Google Fonts (Oswald, Barlow)

## 📁 Folder Structure

Ensure the following folders and files exist in your project root:
/
├── index.html
├── css/
│ ├── plugins.css
│ └── style.css
├── js/
│ ├── jquery-3.6.3.min.js
│ ├── bootstrap.min.js
│ ├── isotope.pkgd.min.js
│ └── ... (other scripts)
├── img/
│ ├── logo.png
│ ├── favicon.png
│ ├── slider/
│ └── classes/
├── Photos & videos/ (or rename to assets/gallery)
│ ├── photos/
│ │ ├── 1.jpg
│ │ ├── 2.jpg
│ │ └── ...
│ └── Videos/
│ ├── 1.mp4
│ ├── 2.mp4
│ └── ...
└── fitzone-video.mp4 (homepage background video)


> **Note:** The folder name `Photos & videos` contains spaces and an ampersand. If your server or Git does not handle these well, consider renaming it to `assets/gallery` (and update the HTML paths accordingly). The current code uses URL‑encoded paths (`Photos%20%26%20videos`) to work correctly.

## 🔧 Setup & Installation

1. **Clone the repository**  
   ```bash
   git clone https://github.com/yourusername/fitzone-website.git
