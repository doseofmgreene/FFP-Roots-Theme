# FFP Roots Theme

**Custom BigCommerce Stencil theme for EVAqua store**

This is a customized version of the Roots theme (based on Cornerstone v6.1.1) specifically tailored for the EVAqua store. The theme includes custom page templates, Bootstrap integration for info pages, and various enhancements for product display and navigation.

## Features

- **Custom Info Pages**: Special page template (`info`) for product information pages with centered headings and Bootstrap utility classes
- **Bootstrap Integration**: Scoped Bootstrap utilities for info pages only, including grid, flex, spacing, and component classes
- **Enhanced Navigation**: Dynamic URL generation for product navigation with `/info/` suffix
- **Custom Product Display**: GraphQL integration for custom product listings
- **Responsive Design**: Mobile-first approach with custom breakpoints
- **Page Builder Support**: Full integration with BigCommerce Page Builder

## Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Initialize Stencil CLI:**
   ```bash
   stencil init
   ```
   This will prompt you to enter your BigCommerce store credentials.

3. **Start development server:**
   ```bash
   stencil start
   ```
   The theme will be available at `http://localhost:3000`

## Development

### Building the Theme

**Development build:**
```bash
npm run build
```

**Production build:**
```bash
npm run build:prod
```

**Bundle for upload:**
```bash
stencil bundle
```

**Push to store:**
```bash
stencil push
```

### Custom Page Templates

The theme includes a custom page template for "info" pages:

- **Template Location**: `templates/pages/custom/page/info.html`
- **Usage**: In BigCommerce admin, edit a page and select "info" from the "Template Layout File" dropdown
- **Features**: 
  - Centered page heading
  - Full-width layout (no container)
  - Bootstrap utility classes available
  - Page Builder widget support

### Custom Styles

- **Global Custom Styles**: `assets/scss/custom.scss`
- **Info Page Bootstrap**: `assets/scss/info-bootstrap.scss`
- **Page-Specific Styles**: `assets/scss/pages/`
  - `info-page.scss` - General info page styles
  - `nexus.scss` - Nexus page specific styles
  - `infocircle.scss` - Info circle component
  - `info-btns.scss` - Custom button styles for info pages
  - `flexible-layout.scss` - Flexible layout component

### Custom Components

- **Two Images Flex Layout**: `templates/components/common/two-images-flex.html`
  - Responsive two-column image layout with Bootstrap flex utilities

## Project Structure

```
Roots-5.2.2/
├── assets/
│   ├── scss/          # Stylesheets
│   │   ├── custom.scss
│   │   ├── info-bootstrap.scss
│   │   └── pages/     # Page-specific styles
│   ├── js/            # JavaScript files
│   └── img/           # Images and icons
├── templates/
│   ├── components/    # Reusable components
│   ├── layout/        # Layout templates
│   └── pages/         # Page templates
│       └── custom/
│           └── page/
│               └── info.html  # Custom info page template
├── lang/              # Language files
└── config.json        # Theme configuration
```

## Configuration

### Theme Settings

Theme settings can be configured in the BigCommerce admin panel under **Storefront** → **Themes** → **Customize**.

### Custom Fields

The theme supports custom fields for pages:
- **Meta Description**: Can be used for custom breadcrumbs or page metadata
- **Short Page Title**: For alternative page titles

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- IE11 (limited support)

## Version

- **Theme Base**: Roots 5.2.2 (Cornerstone v6.1.1)
- **Custom Version**: FFP Roots Theme for EVAqua

## Contributing

When making changes to the theme:

1. Test locally using `stencil start`
2. Build the theme with `stencil bundle`
3. Test on a staging store before pushing to production
4. Document any new custom templates or components

## Support

For issues or questions related to:
- **BigCommerce Stencil**: [Stencil Documentation](https://developer.bigcommerce.com/stencil-docs)
- **Roots Theme**: [Roots Theme Documentation](https://github.com/bigcommerce/stencil-theme)
- **EVAqua Customizations**: Contact the development team

## License

This theme is based on the Roots theme by BigCommerce. Custom modifications are proprietary to EVAqua.

---

**Last Updated**: 2024
