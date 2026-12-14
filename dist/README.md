# barbershop-templet
# Bogotá Barber Studio

A Spanish-language barbershop website template for local businesses in Bogotá, Colombia. Built with HTML, CSS, and vanilla JavaScript, it combines a black-and-gold design with responsive layouts and accessibility features.

**Project status:** Portfolio and demonstration template. Sample business information, prices, staff, reviews, and promotions are illustrative. Reservations, payments, and administration are demonstrations rather than connected business services.

## Features

- Spanish interface (`es-CO`) with service prices in Colombian pesos (COP).
- Responsive navigation and layouts for phones, tablets, and desktops.
- Homepage, service menu, image gallery, about section, sample staff, and sample reviews.
- Gallery filters and an accessible image-viewing dialog.
- General Bogotá map, sample opening hours, and contact section.
- Configurable WhatsApp, Instagram, Facebook, TikTok, Google reviews, and directions links.
- Booking demo with service, barber, date, and time selection.
- Promotional-code demo, illustrative loyalty card, FAQ assistant, and local dashboard.
- High-contrast and larger-text controls.

## Technology

HTML5, CSS3, and vanilla JavaScript power the website. Browser storage holds demonstration data. Optional Node.js scripts provide a local preview server and create a source-code ZIP. No package installation or build step is required.

## Run locally

1. Extract the downloaded project and open its folder in Visual Studio Code.
2. If Node.js is installed, open a terminal in the project folder and run:

   ```sh
   node preview.mjs
   ```

3. Open [http://127.0.0.1:4173](http://127.0.0.1:4173) in your browser.
4. Stop the server with `Ctrl+C`.

For a quick visual preview, you can also open `dist/index.html` directly. A local HTTP server is recommended for more consistent browser behavior. Internet access is needed for the external photographs, fonts, and map.

## Project files

| File | Purpose |
| --- | --- |
| `dist/index.html` | Page content, sections, forms, and dialogs |
| `dist/styles.css` | Colors, typography, responsive layouts, and accessibility styles |
| `dist/app.js` | Contact configuration and interactive demonstrations |
| `dist/assets/logo.svg` | Sample barbershop logo |
| `preview.mjs` | Local static preview server |
| `package-source.mjs` | Generates the downloadable source-code ZIP |
| `README.md` | Project documentation |

Keep the `dist/` directory when uploading this project: it contains the website files.

## Customize the template

### Business information

Edit `dist/index.html` to replace the sample business name, text, staff, reviews, opening hours, and location. Update the page title and description. Replace the sample logo and stock photographs with authorized business assets, and update each image's alternative text.

The embedded map currently shows Bogotá in general. Configure the business's actual location before sharing the site with customers.

### Contact and social links

Edit the `CONTACT` object near the top of `dist/app.js`:

```js
const CONTACT = {
  whatsapp: '',
  instagram: '',
  facebook: '',
  tiktok: '',
  googleReviews: '',
  directions: ''
};
```

Use full HTTPS URLs for social, review, and directions links. For WhatsApp, use the business number with its country code and digits only, without spaces or a plus sign. Unconfigured buttons display an explanatory message.

### Services and prices

Update the service descriptions and prices in `dist/index.html` and the matching `SERVICES` object in `dist/app.js`. Update staff options and the `BARBERS` object together when changing the sample team.

### Styling

Edit the CSS variables at the top of `dist/styles.css` to adjust the color palette and typography. Responsive breakpoints, reduced-motion styles, forced-color support, and print styles are included in the same file.

## How the demonstrations work

| Feature | Current behavior |
| --- | --- |
| Reservations | Stores test appointments in the current browser; availability is not shared between visitors or devices |
| Barber availability | Checks overlapping demo appointments by service duration and barber within the current local data |
| Cancellation | Allows cancellation and restoration when the demo time is still available and in the future |
| Promotion | `BIENVENIDO10` applies a 10% demo discount when no active reservation has already used it |
| Payments | Displays payment-at-location or a simulated 20% deposit; processes no money and collects no card details |
| Reminders | Downloads an `.ics` calendar event with a one-hour reminder; the visitor must import it into a calendar |
| Loyalty | Shows an illustrative five-visit rewards card; does not track completed visits |
| Assistant | Answers common questions using local rules; is not connected to an AI model |
| Dashboard | Shows local demo bookings and counters, with JSON export and data clearing; has no authentication |

Use fictional names when testing. The dashboard is not suitable for storing real customer records. Demo bookings do not notify the business or confirm real availability. Public holidays are not individually accounted for.

## Accessibility

The template includes:

- Semantic page landmarks, structured headings, and a skip-to-content link.
- Spanish document language and alternative text for content images.
- Keyboard-operable controls and visible focus indicators.
- Labeled form fields, associated help text, and an error summary that links to invalid fields.
- Announced errors, status updates, and assistant responses.
- Native modal dialogs with keyboard dismissal and focus handling.
- High-contrast and larger-text preferences, browser zoom support, reduced-motion styles, and forced-color styles.

Initial checks covered JavaScript syntax, HTML labels, heading structure, image alternatives, and ARIA references. Full browser, mobile-device, and assistive-technology testing remains necessary. Test with tools such as NVDA, VoiceOver, or TalkBack and with people who use assistive technology before a customer launch. This project does not claim WCAG certification.

## Privacy and external assets

Demo appointments and activity counters use browser storage when available. They are not sent to a shared application database. The local dashboard includes an option to clear demo records and counters; display preferences are stored separately.

Photographs load from Unsplash, typography from Google Fonts, and the embedded map from Google Maps. These services receive normal connection information when their resources load. Check the applicable asset permissions and provide appropriate business privacy information before production use.

## Uploading and hosting

Upload the extracted source files to your repository, preserving the directory structure. Review files before committing, and exclude passwords, API keys, private customer information, and environment-secret files. Secrets must never be placed in public browser JavaScript.

The directory to publish is **`dist/`**, with `index.html` at its top level. For GitHub Pages, a GitHub Actions workflow can publish `dist/`; branch-based publishing supports the repository root or `/docs`. See [GitHub's publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

Review [GitHub Pages usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) before choosing it for a live commercial business. Keeping source code on GitHub does not require hosting the website there.

## Source-code download

The website footer links to `codigo-fuente.zip`. Generate or refresh that file after editing the project:

```sh
node package-source.mjs
```

This creates `dist/codigo-fuente.zip`. Include the generated ZIP when publishing if you want the download button to work, or remove the button if you do not want visitors downloading the source.

## Before using with customers

Connect a shared booking system, secure administration, and a payment provider if needed. Add real messaging, loyalty tracking, or an AI service only when those capabilities are configured. Verify business details, replace sample reviews, define booking and cancellation terms, and complete accessibility testing.

## Credits and license

Created by Marcel Wilson with AI assistance. The template uses stock photographs from Unsplash and the DM Sans and Playfair Display typefaces through Google Fonts.

No project license is currently included. Choose and add a `LICENSE` file before presenting the repository as available for reuse. Third-party assets remain subject to their own terms.

