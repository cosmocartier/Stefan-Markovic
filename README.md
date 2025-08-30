# Stefan Markovic Portfolio Website

A modern, animated portfolio website for Stefan Markovic, an independent developer based in Toronto. Built with Next.js 14, featuring advanced GSAP animations, smooth scrolling, and a professional design.

## 🚀 Features

### Core Functionality
- **Responsive Design**: Optimized for all device sizes
- **Advanced Animations**: GSAP-powered smooth animations and transitions
- **Smooth Scrolling**: Locomotive Scroll integration for enhanced user experience
- **Preloader**: Custom animated loading screen
- **Interactive Navigation**: Animated menu with smooth transitions
- **Portfolio Showcase**: Detailed project presentations
- **Photo Gallery**: Photography work showcase
- **Contact Information**: Professional contact details and form

### Technical Features
- **Next.js 14**: Latest React framework with App Router
- **GSAP Animations**: Professional-grade animations with custom easing
- **Custom CSS**: Tailored styling for unique design
- **Performance Optimized**: Optimized images and animations
- **SEO Ready**: Meta tags and structured content
- **Modern JavaScript**: ES6+ features and modern React patterns

## 📁 Project Structure

```
stefan-markovic/
├── public/                 # Static assets
│   ├── about/             # About page images
│   ├── assets/            # General assets
│   ├── home/              # Home page images
│   └── portfolio/         # Portfolio project images
├── src/
│   └── app/               # Next.js App Router
│       ├── about/         # About page
│       ├── components/    # Reusable components
│       │   ├── Footer/    # Footer component
│       │   ├── Menu/      # Navigation menu
│       │   ├── MenuBar/   # Menu bar component
│       │   └── MenuBtn/   # Menu button
│       ├── contact/       # Contact page
│       ├── fonts/         # Custom fonts
│       ├── lib/           # Utility libraries
│       │   └── SplitType/ # Text splitting utility
│       ├── photos/        # Photo gallery page
│       ├── portfolio/     # Portfolio page
│       │   └── project/   # Individual project pages
│       ├── globals.css    # Global styles
│       ├── home.css       # Home page styles
│       ├── layout.js      # Root layout
│       └── page.js        # Home page
├── .eslintrc.json         # ESLint configuration
├── .gitignore            # Git ignore rules
├── jsconfig.json         # JavaScript configuration
├── next.config.mjs       # Next.js configuration
├── package.json          # Dependencies and scripts
└── README.md             # This file
```

## 🛠️ Prerequisites

Before running this application, ensure you have the following installed:

- **Node.js** (version 18.0.0 or higher)
- **npm** (comes with Node.js) or **yarn** or **pnpm**
- **Git** (for version control)

### Node.js Installation

#### Windows
1. Download Node.js from [nodejs.org](https://nodejs.org/)
2. Run the installer and follow the setup wizard
3. Verify installation: `node --version` and `npm --version`

#### macOS
```bash
# Using Homebrew
brew install node

# Or download from nodejs.org
```

#### Linux (Ubuntu/Debian)
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd stefan-markovic
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 🚀 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint for code quality

## 🎨 Customization

### Content Updates

#### Personal Information
Update personal details in `src/app/components/Menu/menuContent.js`:
```javascript
export const address = [
  "Your Name",
  "Your Address",
  "Your City, Province",
  "Your Country",
];

export const contactInfo = [
  "your-email@example.com",
  "your-job-email@example.com",
  "Your Phone Number",
];
```

#### Social Media Links
Update social media URLs in the same file:
```javascript
export const socials = [
  { label: "Instagram", url: "https://instagram.com/yourusername" },
  { label: "LinkedIn", url: "https://linkedin.com/in/yourusername" },
  { label: "Twitter", url: "https://twitter.com/yourusername" },
  { label: "Facebook", url: "https://facebook.com/yourusername" },
];
```

#### Portfolio Projects
Add your projects to the portfolio page in `src/app/portfolio/page.jsx`

#### Photos
Replace images in `public/photos/` directory and update the gallery in `src/app/photos/page.jsx`

### Styling
- Global styles: `src/app/globals.css`
- Page-specific styles: Each page has its own CSS file
- Component styles: Each component has its own CSS file

## 🌐 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy

### Netlify

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Drag and drop the `.next` folder to Netlify
   - Or connect your Git repository for automatic deployments

### Traditional Server Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Install PM2 (Process Manager)**
   ```bash
   npm install -g pm2
   ```

3. **Start the application**
   ```bash
   pm2 start npm --name "stefan-portfolio" -- start
   ```

4. **Setup Nginx (Optional)**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

### Docker Deployment

1. **Create Dockerfile**
   ```dockerfile
   FROM node:18-alpine

   WORKDIR /app

   COPY package*.json ./
   RUN npm ci --only=production

   COPY . .
   RUN npm run build

   EXPOSE 3000

   CMD ["npm", "start"]
   ```

2. **Build and run**
   ```bash
   docker build -t stefan-portfolio .
   docker run -p 3000:3000 stefan-portfolio
   ```

## 🔧 Environment Variables

Create a `.env.local` file in the root directory for environment-specific variables:

```env
NEXT_PUBLIC_SITE_URL=https://your-domain.com
NEXT_PUBLIC_GA_ID=your-google-analytics-id
```

## 📱 Performance Optimization

### Images
- Use Next.js Image component for automatic optimization
- Compress images before adding to `public/` directory
- Use appropriate image formats (WebP, AVIF)

### Animations
- GSAP animations are optimized for performance
- Use `useGSAP` hook for proper cleanup
- Implement intersection observers for scroll-triggered animations

### Code Splitting
- Next.js automatically handles code splitting
- Components are lazy-loaded when needed

## 🐛 Troubleshooting

### Common Issues

1. **Port 3000 already in use**
   ```bash
   # Kill the process using port 3000
   lsof -ti:3000 | xargs kill -9
   # Or use a different port
   npm run dev -- -p 3001
   ```

2. **GSAP animations not working**
   - Ensure GSAP is properly imported
   - Check browser console for errors
   - Verify GSAP plugins are registered

3. **Build errors**
   ```bash
   # Clear Next.js cache
   rm -rf .next
   npm run build
   ```

4. **Dependencies issues**
   ```bash
   # Clear node_modules and reinstall
   rm -rf node_modules package-lock.json
   npm install
   ```

## 📚 Dependencies

### Core Dependencies
- **Next.js 14.2.13**: React framework
- **React 18**: UI library
- **React DOM 18**: React rendering

### Animation Libraries
- **GSAP 3.12.5**: Professional animation library
- **@gsap/react 2.1.1**: React integration for GSAP
- **@studio-freight/react-lenis 0.0.47**: Smooth scrolling
- **@studio-freight/locomotive-scroll 0.0.8**: Scroll animations

### Development Dependencies
- **ESLint 8**: Code linting
- **eslint-config-next 14.2.13**: Next.js ESLint configuration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Stefan Markovic**
- Email: contact@stefanmarkovic.fr
- Job Email: job@stefanmarkovic.fr
- Phone: 01 62 31 82 42

## 🙏 Acknowledgments

- **Codegrid**: Original design and development inspiration
- **GSAP**: For powerful animation capabilities
- **Next.js Team**: For the amazing React framework
- **Studio Freight**: For smooth scrolling libraries

---

**Note**: This is a portfolio website template. Please update all personal information, images, and content to reflect your own work and experience before deploying.
