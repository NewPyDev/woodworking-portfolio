# Woodworking Portfolio

Professional portfolio website showcasing woodworking expertise, CNC operation, and CAD/CAM design skills.

## 🌐 Live Site
Once deployed: `https://newpydev.github.io/woodworking-portfolio/`

## 🛠️ Technologies Used
- HTML5
- CSS3 (Custom design with woodworking theme)
- Vanilla JavaScript
- Google Fonts (Inter, Playfair Display)

## 📁 Project Structure
```
woodworking-portfolio/
├── index.html          # Main HTML file
├── style.css           # Styling with wood-themed design
├── script.js           # Interactive features
├── assets/             # Images and media
│   ├── hero-bg.png     # Hero section background
│   ├── project1.png    # Project placeholder 1
│   ├── project2.png    # Project placeholder 2
│   └── (your photos here)
└── README.md           # This file
```

## 🖼️ How to Replace Placeholder Images

### Step 1: Prepare Your Photos
1. Resize your images to appropriate dimensions:
   - **Hero background**: 1920x1080px (landscape)
   - **Project images**: 800x600px (landscape)
2. Save them as `.png` or `.jpg` files
3. Use descriptive names like `cabinet-project.jpg`, `furniture-set.jpg`, etc.

### Step 2: Upload to Assets Folder
1. Navigate to the `assets/` folder
2. Copy your project photos into this folder
3. You can keep the placeholder images or delete them

### Step 3: Update HTML References
Open `index.html` and find the project cards (around line 114-186). Update the image sources:

**Before:**
```html
<img src="assets/project1.png" alt="Custom Cabinet Design">
```

**After:**
```html
<img src="assets/your-photo-name.jpg" alt="Your Project Description">
```

### Step 4: Update Project Details
For each project card, update:
- **Project Title**: `<h3 class="project-title">Your Project Name</h3>`
- **Description**: `<p class="project-description">Your project details...</p>`
- **Tech Tags**: Add/remove `<span class="tech-tag">Software Name</span>` as needed

## 📝 How to Add More Projects

To add additional projects, copy this template in the projects section:

```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/your-image.jpg" alt="Project Name">
        <div class="project-overlay">
            <span class="project-tag">Category</span>
        </div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Project Title</h3>
        <p class="project-description">
            Your project description here...
        </p>
        <div class="project-tech">
            <span class="tech-tag">Polyboard</span>
            <span class="tech-tag">ArtCAM</span>
            <span class="tech-tag">CNC</span>
        </div>
    </div>
</div>
```

## 🚀 Deployment to GitHub Pages

### Initial Setup
1. Create a new repository on GitHub named `woodworking-portfolio`
2. Initialize Git in this folder (instructions below)
3. Push to GitHub
4. Enable GitHub Pages in repository settings

### Git Commands
```bash
# Navigate to the project folder
cd d:\Portfolio\woodworking-portfolio

# Initialize Git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Woodworking portfolio"

# Add remote (replace with your GitHub username)
git remote add origin https://github.com/NewPyDev/woodworking-portfolio.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under **Source**, select **main** branch
4. Click **Save**
5. Your site will be live at: `https://newpydev.github.io/woodworking-portfolio/`

## ✏️ Customization Tips

### Change Colors
Edit the CSS variables in `style.css` (lines 1-20):
```css
:root {
    --wood-dark: #3e2723;      /* Dark wood tone */
    --wood-medium: #5d4037;    /* Medium wood tone */
    --secondary: #c9a961;      /* Gold accent */
    /* Modify these to match your brand */
}
```

### Update Contact Information
In `index.html`, find the contact section (around line 242) and update:
- Email address
- LinkedIn URL
- Location

### Modify About Section
Edit the about section (around line 59) to add more details about your experience, achievements, or specializations.

## 📱 Responsive Design
The portfolio is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones

## 🆘 Need Help?
If you encounter any issues:
1. Make sure all file paths are correct
2. Check that images are in the `assets/` folder
3. Verify Git is installed: `git --version`
4. Ensure you're logged into GitHub

## 📄 License
Personal portfolio - All rights reserved.

---

**Built with precision and passion** 🪵✨
