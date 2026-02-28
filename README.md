# Sanya Srivastava - Personal Portfolio Website

A modern, responsive personal portfolio website showcasing professional experience, publications, work samples, and technical projects in public policy, impact measurement, and data for social good.

## 🌟 Features

- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **7 Main Sections**:
  - Home/Hero with gradient background
  - About (professional background and expertise areas)
  - CV (education, current position, technical skills)
  - Publications (5 research pieces and blog posts)
  - Work Samples & Portfolio (7 detailed case studies)
  - Code Projects (3 technical demonstrations)
  - Contact (email, location, social links)

- **Client Confidentiality** - All client/organization names anonymized in portfolio section
- **PDF Downloads** - Downloadable CV and work samples
- **Social Integration** - LinkedIn and GitHub links
- **Smooth Navigation** - Sticky navigation with smooth scrolling
- **Accessibility** - Semantic HTML and keyboard navigation support

## 📁 Project Structure

```
├── index.html                 # Main website file
├── css/
│   └── style.css             # All styling and responsive design
├── js/
│   └── script.js             # Interactive functionality
├── assets/
│   ├── README.md             # Instructions for adding PDFs
│   ├── Sanya.Srivastava__Resume.pdf (add this file)
│   ├── work-samples.pdf (add this file)
│   └── measurement-learning-system.pdf (add this file)
└── README.md                 # This file
```

## 🚀 Quick Start

### 1. Add Your PDF Files

Place these files in the `assets/` folder:
- `Sanya.Srivastava__Resume.pdf` - Your resume/CV
- `work-samples.pdf` - Your portfolio document
- `measurement-learning-system.pdf` - Watson Institute case study

See `assets/README.md` for detailed instructions.

### 2. View Locally

Simply open `index.html` in your web browser to view the website.

### 3. Deploy Online

**Option A: GitHub Pages (Recommended)**
1. Create a new GitHub repository
2. Upload all project files
3. Go to Settings > Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/repository-name`

**Option B: Netlify**
1. Drag and drop your project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site will be instantly deployed

**Option C: Vercel**
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project folder
3. Follow the prompts

## 📝 Content Overview

### Publications (5 pieces)
1. The Global 'Syndemic' - Climate & Health (Warwick, 2021)
2. Reproductive Health of Tribal Women in Jharkhand (Sciences Po, 2021)
3. Informal Healthcare Payments Comparative Analysis (Sciences Po, 2021)
4. Gender Equality in Bhutanese Politics (CGAP, 2021)
5. Algorithmic Bias in AI (Medium, 2022)

### Work Samples (7 projects)
1. **NEW**: Impact Fellowships Measurement System (MEL Design)
2. Reparations Policy Analysis (Policy Research)
3. CRM Integration Rollout (Operations Strategy)
4. Education Learning Gains Analysis (Impact Evaluation - Zambia)
5. Gig Worker Financial Stability (Behavioral Design)
6. Fintech SME Lending Impact (Impact Measurement - Mexico)
7. BNPL Impact Methodology (MEL Framework)

### Code Projects (3 demonstrations)
1. Python: Web Scraping & Automation (Selenium)
2. STATA: Impact Evaluation & Causal Analysis (Probit Regression)
3. R: Geospatial Visualization (ggplot2 heatmaps)

## 🎨 Customization

### Update Personal Information

Edit `index.html` to update:
- Name and title (in `<title>` and hero section)
- Professional background (About section)
- Education and experience (CV section)
- Contact information (Contact section)

### Change Colors

Edit `css/style.css` - look for the `:root` section at the top:

```css
:root {
    --primary-color: #2563eb;    /* Main blue */
    --secondary-color: #1e40af;  /* Darker blue */
    --accent-color: #7c3aed;     /* Purple accent */
    /* ... other colors ... */
}
```

### Modify Content Sections

All content is in `index.html`. Each section has clear HTML structure:
- Hero: `.hero`
- About: `#about`
- CV: `#cv`
- Publications: `#publications`
- Portfolio: `#portfolio`
- Code: `#code`
- Contact: `#contact`

### Add/Remove Portfolio Items

Find the `.portfolio-grid` section in `index.html` and:
- Copy an existing `.portfolio-card` div
- Update the content (title, description, findings, etc.)
- Adjust tags and links as needed

## 🛠 Technical Details

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript** - No framework dependencies
- **Font Awesome** - Icons (via CDN)
- **Google Fonts** - Inter typeface (via CDN)

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance
- Fast loading (~60KB total HTML/CSS/JS)
- Optimized animations
- CDN resources for fonts and icons
- No heavy frameworks or libraries

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## ♿ Accessibility Features

- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- Proper heading hierarchy
- Alt text for icons (via Font Awesome)
- High contrast text
- Focus indicators

## 🔒 Privacy & Confidentiality

All client and organization names have been anonymized in the Work Samples section as requested. Projects are described by:
- Type (e.g., "Policy Research", "Impact Measurement")
- Geography (e.g., "California", "Mexico")
- Sector (e.g., "Education", "Financial Inclusion")

This protects client confidentiality while showcasing methodology, findings, and impact.

## 📧 Contact Information

- **Email**: sanyasrivastava@uchicago.edu
- **LinkedIn**: [linkedin.com/in/sanya-srivastava-106484128](https://www.linkedin.com/in/sanya-srivastava-106484128/)
- **GitHub**: [github.com/sanyaasrivastava/Sample-Codes2](https://github.com/sanyaasrivastava/Sample-Codes2/tree/main)
- **Location**: Chicago, IL, USA

## 📄 License

This is a personal portfolio website. All content © 2024 Sanya Srivastava.

## 🙏 Credits

- Design & Development: Custom built for Sanya Srivastava
- Icons: [Font Awesome](https://fontawesome.com/)
- Fonts: [Google Fonts (Inter)](https://fonts.google.com/specimen/Inter)
- Color Palette: Custom blue-purple gradient theme

## 🚨 Important Notes

1. **Add PDF files** to the `assets/` folder before deploying
2. **Test locally** first by opening `index.html` in a browser
3. **Update links** if you change PDF filenames
4. **Maintain anonymization** when adding new portfolio items
5. **Keep backups** of your files before making major changes

## 📈 Future Enhancements (Optional)

Consider adding these features later:
- Blog section for new writings
- Photo gallery
- Testimonials section
- Contact form with email integration
- Analytics (Google Analytics)
- Dark mode toggle
- Multi-language support

## 🆘 Troubleshooting

**PDFs not downloading?**
- Check that files are in the `assets/` folder
- Verify filenames match exactly (case-sensitive)
- Ensure files are not corrupted

**Mobile menu not working?**
- Check that `js/script.js` is loaded
- Open browser console for JavaScript errors
- Try clearing browser cache

**Styling looks broken?**
- Verify `css/style.css` is in the correct location
- Check for CSS syntax errors
- Ensure Google Fonts and Font Awesome CDN links work

**Smooth scrolling not working?**
- JavaScript must be enabled in browser
- Check `js/script.js` is loaded correctly
- Test in a different browser

## 📞 Support

For questions or issues with this website:
1. Check this README first
2. Review `assets/README.md` for PDF instructions
3. Inspect browser console for errors
4. Contact the developer who created this for you

---

**Last Updated**: February 2024  
**Version**: 2.0 (with Watson Institute MEL system added)

🌟 **Ready to showcase your impact work to the world!**
