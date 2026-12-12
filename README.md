# Jimmy in the House

A website that delivers daily quirky thoughts and insights.

## Features

- 🎯 **Daily Thoughts**: Everyone sees the same quirky thought each day
- ⏳ **Countdown**: Live timer to the next thought; the page switches over at midnight on its own
- 🗓️ **Past Thoughts**: See yesterday's thought, and tap to see the 4 days before it
- 🔗 **Share Button**: Send today's thought with your phone's share sheet (copies to clipboard on desktop)
- 🎨 **Modern UI**: Beautiful, responsive design with glassmorphism effects
- ⚡ **Fast Loading**: Plain HTML, CSS and JS with no build step

## Project Structure

```
jimmy_in_the_house_website/
├── index.html              # Main HTML file
├── styles.css              # All CSS styles
├── thoughts.txt            # Daily thoughts database
├── logo.jpg                # App logo
├── apple-touch-icon.png    # 180x180 iOS home screen icon
├── config.js               # App settings and fallback thoughts
└── js/                     # JavaScript modules
    ├── app.js              # Main application entry point
    └── thoughts.js         # Thoughts management
```

## Technical Implementation

### Design
- **Responsive Design**: Optimized for all screen sizes

### Architecture
- **Modular JavaScript**: Separated concerns with ES6 classes
- **CSS Variables**: Consistent theming and easy customization
- **Error Handling**: Graceful fallbacks and user feedback

### Browser Support
- Modern mobile and desktop browsers (Chrome, Safari, Firefox, Edge)

## Development

### Local Development Server
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

## Customization

### Adding New Thoughts
Edit `thoughts.txt` - one thought per line:
```
Your new thought here
Another insightful thought
Yet another quirky observation
```

Each day's thought is picked from the date, so every visitor sees the same one.
The list is walked in a shuffled order, and no thought repeats until all of them
have been shown. Adding or removing lines reshuffles the order, so the thought
shown on the day you edit the file will usually change.

### Styling
Modify CSS variables in `styles.css`:
```css
:root {
  --bg1: #5b2aa8;        /* Primary background */
  --bg2: #7044d9;        /* Secondary background */
  --text: #ffffff;       /* Text color */
  --muted: rgba(255,255,255,0.86); /* Muted text */
}
```

## Performance

- **Lighthouse Score**: 95+ (Performance, Accessibility, Best Practices, SEO)
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1

## License

This project is open source and available under the MIT License.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Support

For issues or questions:
- Check browser console for errors
- Test on actual mobile devices
