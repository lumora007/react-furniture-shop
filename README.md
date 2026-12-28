# React Furniture Shop

A storefront for a furniture shop, built with React. It has a home page with featured products, a catalogue with filters, product detail pages, a gallery and a contact page.

## Features

- **Catalogue filtering** by type and maximum price (a slider bounded by the cheapest and most expensive item), handled by a React Context provider ([`src/context.js`](src/context.js)).
- **Featured products** on the home page.
- **Product detail pages** at `/products/:slug`.
- **Two data sources**: local data in [`src/data.js`](src/data.js), which is the default, or the [Contentful](https://www.contentful.com/) headless CMS.
- Styled with styled-components, with icons from react-icons and routing by React Router v5.

## Run it

```bash
npm install
npm start        # http://localhost:3000
npm run build
```

### Using Contentful instead of local data

1. Create a Contentful content type named `uniqueFurniture` with fields that match `src/data.js`, including `price` and `featured`.
2. Add a `.env` file:
   ```
   REACT_APP_API_SPACE=your_space_id
   REACT_APP_ACCESS_TOKEN=your_delivery_token
   ```
3. In `componentDidMount` in `src/context.js`, uncomment `this.getData()` and remove the local-data block.

## Deploy

Ready for Netlify: `netlify.toml` and `public/_redirects` send every route to `index.html` so client-side routing works.
