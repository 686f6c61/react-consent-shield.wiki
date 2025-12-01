<p align="center">
  <img src="https://img.shields.io/npm/v/react-consent-shield.svg?style=for-the-badge&color=blue" alt="npm version"/>
  <img src="https://img.shields.io/badge/React-18%20%7C%2019-61dafb.svg?style=for-the-badge&logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-5.3+-3178c6.svg?style=for-the-badge&logo=typescript" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/coverage-100%25-brightgreen.svg?style=for-the-badge" alt="Coverage"/>
</p>

# react-consent-shield

A React library for cookie consent management that **actually blocks tracking scripts** until users give consent. Unlike banners that only show a popup, this library intercepts script loading at the DOM level, preventing analytics, marketing, and tracking scripts from executing before the user makes a choice.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Real Script Blocking** | Actually blocks tracking scripts until consent is given |
| **52 Privacy Laws** | GDPR, CCPA, LGPD, POPIA, PDPA and regional variations |
| **274 Service Presets** | Google Analytics, Meta Pixel, Hotjar, TikTok, and more |
| **Google Consent Mode v2** | Full integration with automatic consent signal updates |
| **Cookie Scanner** | Detects undeclared cookies for compliance auditing |
| **Audit Logging** | Cryptographically verified consent records |
| **10 Languages** | EN, ES, DE, FR, PT, IT, NL, PL, JA, ZH |
| **WCAG 2.2 AA** | Full keyboard navigation and screen reader support |

---

## Quick Start

```bash
npm install react-consent-shield
```

```tsx
import {
  ConsentProvider,
  ConsentBanner,
  ConsentModal,
  googleAnalytics,
  metaPixel,
} from 'react-consent-shield';

function App() {
  return (
    <ConsentProvider
      config={{
        services: [googleAnalytics, metaPixel],
      }}
    >
      <YourApp />
      <ConsentBanner />
      <ConsentModal />
    </ConsentProvider>
  );
}
```

---

## Documentation

### Getting Started
- [[Getting-Started]] - Installation and basic setup
- [[Configuration]] - All provider, banner, and modal options
- [[Frameworks]] - Next.js, Vite, plain HTML examples

### Core Concepts
- [[Components]] - ConsentProvider, ConsentBanner, ConsentModal, ConsentScript
- [[Hooks]] - useConsent, useConsentCategory, useConsentService, useGeoDetection
- [[Service-Presets]] - 274 pre-configured services and custom presets
- [[Script-Blocking]] - How script blocking works

### Features
- [[Granular-Consent]] - Category-level and service-level consent
- [[Google-Consent-Mode]] - Integration with Google Consent Mode v2
- [[Geo-Detection]] - Automatic law detection based on location
- [[Cookie-Scanner]] - Detect undeclared cookies
- [[Audit-Logging]] - Cryptographically verified consent records
- [[Compliance-Report]] - Generate reports for privacy audits
- [[Consent-Versioning]] - Auto-detect service changes
- [[Subdomain-Sharing]] - Share consent across subdomains
- [[i18n]] - Internationalization and custom translations
- [[Age-Verification]] - COPPA/GDPR-K compliance

### Privacy Laws
- [[GDPR]] - European Union
- [[UK-GDPR]] - United Kingdom
- [[CCPA]] - California, USA
- [[US-State-Laws]] - Other US states
- [[LGPD]] - Brazil
- [[PIPEDA]] - Canada
- [[POPIA]] - South Africa
- [[Asia-Pacific]] - PDPA, PIPL, etc.
- [[Latin-America]] - Regional laws
- [[Middle-East]] - Regional laws
- [[Russia]] - Russian Federation

### Advanced
- [[Styling]] - CSS variables and customization
- [[Performance]] - Optimization tips
- [[Accessibility]] - WCAG compliance details
- [[Security]] - Security considerations
- [[Troubleshooting]] - Common issues and FAQ

---

## Links

- **npm**: [npmjs.com/package/react-consent-shield](https://www.npmjs.com/package/react-consent-shield)
- **Demo**: [react-consent-shield.onrender.com](https://react-consent-shield.onrender.com)
- **GitHub**: [github.com/686f6c61/react-consent-shield](https://github.com/686f6c61/react-consent-shield)

---

## License

**PolyForm Noncommercial License 1.0.0**

Free for: Personal projects, learning, non-profits, open source

Commercial use requires a license
