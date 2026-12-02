# SolarCare

SolarCare provides solar cleaning, maintenance, and rooftop solar guidance in Ahilyanagar, Maharashtra.

## Website

The website is a single-page responsive experience in `index.html`, featuring interactive Three.js 3D solar scenes, a live panel-array capacity estimate, service information, and a WhatsApp enquiry form.

To preview it, serve the repository with any static web server (the 3D graphics use browser ES modules and a Three.js CDN):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Update the displayed business phone number and email in `index.html` before publishing if they are not the current SolarCare contact details. The model and system capacity are illustrative; the enquiry form opens WhatsApp and does not store data or confirm bookings.
