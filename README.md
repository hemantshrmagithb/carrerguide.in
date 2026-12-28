# CareerGuide.in

A static web application designed to help students explore career paths, government and private options, and academic streams after Class 12.

## Features

- **Streams Overview**: High-level breakdown of **Science**, **Commerce**, and **Arts / Humanities** streams.
- **Career Options by Stream**: Detailed career paths organized by stream.
- **Smart Tips**: Actionable guidance for students deciding on their next steps.
- **FAQs**: Answers to common questions (*"Class 12 ke baad kya?"*).
- **Student Reviews**: Testimonials and feedback from students.
- **Interactive AI Chatbot**: Integrated [Botpress](https://botpress.com/) webchat widget for real-time career guidance.

## Project Structure

```text
.
├── CNAME                        # Custom domain configuration (GitHub Pages)
├── graduation-cap-solid-full.jpg # Site image/icon asset
└── hackathon.html               # Main single-page application (HTML, CSS, JS)
```

## Getting Started

Since this is a static site with no build step, you can run it locally by opening `hackathon.html` directly in your browser or serving the directory with any static file server:

```bash
# Using Python 3
python3 -m http.server 8000
```

Then visit `http://localhost:8000/hackathon.html`.
