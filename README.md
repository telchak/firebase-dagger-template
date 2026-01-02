# Firebase Dagger Template

A minimal Angular SPA template for testing Firebase Hosting deployments with [Dagger](https://dagger.io) CI/CD modules.

## Features

- Angular 21 standalone application
- Pre-configured Firebase Hosting setup
- Space-themed landing page with Dagger logo
- Ready for CI/CD testing

## Usage

### Local Development

```bash
npm install
npm start
```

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

## License

Apache-2.0
