# css-exercises

HTML/CSS project initialized with basic structure.

## Project Structure

```
css-exercises/
├── css/              # Stylesheets
│   └── styles.css
├── assets/           # Static assets
│   └── images/       # Image files
├── index.html        # Main HTML file
└── README.md         # Documentation
```

## Available Scripts

```bash
npm run dev         # Browser-Sync with live reload (localhost:3000)
npm run serve       # Browser-Sync server only
npm run lint:css    # Check CSS with Stylelint
npm run lint:css:fix # Fix CSS automatically
```

## Installation

```bash
npm install
```

## Usage

1. Write your HTML in `index.html`
2. Write your CSS in `css/styles.css`
3. Run `npm run dev` to start development server
4. Browser will automatically reload on changes

## Tips

- Add more CSS files in the `css/` directory as needed
- Place images in `assets/images/`
- Use BEM methodology for CSS class naming
- Run `npm run lint:css` before committing
