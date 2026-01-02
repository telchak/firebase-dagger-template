# Firebase Dagger Template

A minimal Angular SPA template for testing Firebase Hosting deployments with [Dagger](https://dagger.io) CI/CD modules.

## Features

- Angular 21 standalone application
- Pre-configured Firebase Hosting setup
- Space-themed landing page with Dagger logo
- Ready for CI/CD testing

## Getting Started

### Prerequisites

- Node.js 20+ (recommended: use [nvm](https://github.com/nvm-sh/nvm))
- npm 10+

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/telchak/firebase-dagger-template.git
   cd firebase-dagger-template
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open your browser at [http://localhost:4200](http://localhost:4200)

The development server supports hot-reload, so any changes you make will automatically refresh in the browser.

### Build

```bash
npm run build
```

### Deploy with Dagger

```bash
# Deploy to preview channel
dagger call -m github.com/certainty-labs/daggerverse/gcp-firebase deploy-preview \
  --credentials=file:$GOOGLE_APPLICATION_CREDENTIALS \
  --project-id=your-project-id \
  --channel-id=preview \
  --source=.

# Deploy to production
dagger call -m github.com/certainty-labs/daggerverse/gcp-firebase deploy \
  --credentials=file:$GOOGLE_APPLICATION_CREDENTIALS \
  --project-id=your-project-id \
  --source=.
```

## Firebase Configuration

The `firebase.json` is pre-configured for Angular SPA hosting:

```json
{
  "hosting": {
    "public": "dist/firebase-dagger-template/browser",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }]
  }
}
```

## Testing

This template is used for integration testing of the [gcp-firebase Dagger module](https://github.com/certainty-labs/daggerverse/tree/main/gcp-firebase).

## License

Apache-2.0
