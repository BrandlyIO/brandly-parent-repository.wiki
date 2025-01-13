brandly-fe/
├── public/             # Static assets (images, icons, etc.)
├── src/
│   ├── components/    # Reusable React components
│   ├── pages/         # Next.js pages (route-based structure)
│   ├── styles/        # Global and Tailwind CSS configuration
│   ├── utils/         # Utility functions and helpers
│   ├── hooks/         # Custom React hooks
│   ├── contexts/      # Context API providers
│   ├── services/      # API service integrations
│   └── tests/         # Unit and integration tests
├── .env.local          # Environment variables (local development)
├── package.json        # Project dependencies and scripts
└── next.config.js      # Next.js configuration

components/: Contains modular, reusable pieces of the UI.
pages/: Maps directly to application routes.
styles/: Centralized styling using Tailwind CSS and any additional global styles.
utils/: Common helper functions to prevent duplication.
hooks/: Custom hooks for shared logic and improved reusability.
contexts/: Implements Context API for managing global state.
services/: Contains modules for handling network requests and API integrations.
tests/: Includes unit tests and integration tests for maintaining code quality.