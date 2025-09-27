# SmartTech & Beauty Store

A modern e-commerce website for tech and beauty products, built with HTML, CSS (Tailwind), and JavaScript.

## Features

- **Responsive Design**: Works on all devices
- **Product Catalog**: Browse smartphones, laptops, and beauty products
- **Shopping Cart**: Add/remove items with local storage
- **User Authentication**: Demo login system
- **Search & Filter**: Find products by category and price
- **Static Site**: No backend required - perfect for hosting on GitHub Pages or Netlify

## Demo Credentials

- **Admin**: admin@smarttech.com / admin123
- **User**: user@smarttech.com / user123

## Project Structure

```
├── index.html          # Home page
├── login.html          # Login page
├── register.html       # Registration page
├── products.html       # Products catalog
├── about.html          # About page
├── contact.html        # Contact page
├── cart.html           # Shopping cart
├── data/               # Static data files
│   ├── products.json   # Product data
│   └── categories.json # Category data
├── js/                 # JavaScript files
│   └── utils.js        # Utility functions
├── netlify.toml        # Netlify configuration
└── _config.yml         # GitHub Pages configuration
```

## Deployment Options

### Option 1: GitHub Pages

1. **Create a GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to Pages section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click Save

3. **Update Configuration**
   - Edit `_config.yml` and update:
     - `url`: https://yourusername.github.io
     - `baseurl`: /your-repo-name

4. **Your site will be available at**: `https://yourusername.github.io/your-repo-name`

### Option 2: Netlify

1. **Deploy to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Click "Add new site" > "Deploy manually"
   - Drag and drop your project folder
   - Or connect your GitHub repository

2. **Automatic Deployment**
   - Connect your GitHub repository
   - Netlify will automatically deploy on every push
   - Configuration is handled by `netlify.toml`

3. **Custom Domain** (Optional)
   - Go to Site settings > Domain management
   - Add your custom domain

### Option 3: Other Static Hosting

This site works with any static hosting service:
- **Vercel**: Connect GitHub repo or upload files
- **Firebase Hosting**: Use Firebase CLI
- **Surge.sh**: Simple command-line deployment
- **Any Web Server**: Upload files to public_html or www folder

## Local Development

1. **Clone/Download the repository**

2. **Serve the files**
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. **Open in browser**: http://localhost:8000

## Customization

### Adding Products
Edit `data/products.json` to add/modify products:

```json
{
  "id": 7,
  "name": "New Product",
  "price": 999.99,
  "image": "https://example.com/image.jpg",
  "category_name": "Electronics",
  "featured": true
}
```

### Adding Categories
Edit `data/categories.json` to add/modify categories:

```json
{
  "id": 4,
  "name": "New Category",
  "slug": "new-category"
}
```

### Styling
- The site uses Tailwind CSS loaded from CDN
- Custom styles can be added inline or in a separate CSS file
- Modify the color scheme by updating Tailwind classes

### JavaScript Functionality
- Main functionality is in `js/utils.js`
- Cart management uses localStorage
- User authentication uses localStorage (demo purposes)
- Product data is loaded from JSON files

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Security Notes

This is a demo/static site with client-side authentication. For production use:

- Implement real user authentication with a backend
- Use HTTPS
- Sanitize user inputs
- Implement proper session management
- Add CSRF protection for forms

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Support

For questions or issues, please open a GitHub issue or contact support@smarttechbeauty.com.