# Bike Land Web Project Requirements

## 1. General
- Landing Page website for **Bike Land** project.
- Language: **English only** (content).
- Style: **Modern / Animated / Fast**.
- Purpose: Showcase Bike Land products & events + collect visitor booking/contact data.

---

## 2. Core Components
1. **Modern Navbar**
   - Responsive.
   - Includes links: Home, Products, Events, Contact.
   - Animated on scroll/hover.

2. **Hero Section**
   - Bike Land logo (banner-img.png).
   - Catchy heading and tagline.
   - Call To Action button (e.g., "Book Now").

3. **Products & Events Sections**
   - Each product/event with image, short description, and buttons.
   - Supports multiple products (2+) and multiple events.
   - Showcase customer companies (20 total) with related images.

4. **Contact & Booking Form**
   - Fields: Name, Email, Phone, Product.
   - Sends data via **Email or SMS** (integration later).
   - Confirmation message after submission.

5. **Footer**
   - Quick links + Social media icons.

---

## 3. Style & Design
- Use **TailwindCSS** + **Alpine.js** for styling and interactivity.
- Colors extracted from **Bike Land logo**.
- Smooth animations (fade-in, slide, hover effects).
- Dark theme background with vibrant accent colors.

---

## 4. Technical Requirements
- Development with **VS Code + Live Server**.
- **package.json** initialized (npm init -y).
- Only frontend libraries: Tailwind, Alpine.
- Single Page Project (index.html + css/style.css + js/app.js).

---

## 5. Project Structure
```
Bike Land/
│── .vs/
│── css/
│   ├── style.css
│   ├── tailwind.css
│
│── fonts/
│── images/
│   ├── banner/
│   ├── customers/
│   │    ├── company1/
│   │    ├── company2/
│   │    ├── ...
│   │    └── company20/
│   ├── logos/
│   └── products/
│        ├── product1/
│        └── product2/
│
│── js/
│── node_modules/
│── index.html
│── package.json
│── package-lock.json
│── Readme.md
```

---

## 6. Future Add-ons (Optional)
- Advanced animations using **GSAP** or **Framer Motion (React)**.
- Image **Gallery/Slider**.
- Testimonials/Reviews section.
- Online booking with payment integration.
