# General

## Source code

https://github.com/BrandlyIO/brandly-fe

### Requirements
> [!IMPORTANT]  
> Check the version after installation before running `npm` or `git` commands, as there might be issues with the cache or the path to the binary on Windows.
* Github valid [access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) (pay attention to the expiration date)
* [node](https://nodejs.org/en) (npm)
* [git](https://git-scm.com/downloads)

### Download
```
git clone https://<username>:<token>@github.com/BrandlyIO/brandly-fe.git
...
cd brandly-fe
npm install
npm run dev
```

## Tech stack
> [!NOTE]
> The tech stack list will be extended in the future as the project grows.
* HTML, CSS, [TypeScript](https://www.typescriptlang.org/)
* [Next.js](https://nextjs.org/) (+ [React](https://react.dev/))
* [Tailwind CSS](https://tailwindcss.com/)

### Discuss
> [!NOTE]
> Discuss potential dependencies with the team and provide use cases before adding to the project.
* [Zustand](https://zustand-demo.pmnd.rs/) - state management
* [Sass](https://sass-lang.com/)

# Deployment 
todo: move to separate page [?]

## File Structure Overview


```
brandly-fe/
- public/             # Static assets (images, icons, etc.)
- src/
  - components/       # Reusable React components
  - pages/            # Next.js pages (route-based structure)
  - styles/           # Global and Tailwind CSS configuration
  - utils/            # Utility functions and helpers
  - hooks/            # Custom React hooks
  - contexts/         # Context API providers
  - services/         # API service integrations
  - tests/            # Unit and integration tests
- .env.local          # Environment variables (local development)
- package.json        # Project dependencies and scripts
- next.config.js      # Next.js configuration
```

### Explanation

-`components/`: Contains modular, reusable pieces of the UI.

-`pages/`: Maps directly to application routes.

-`styles/`: Centralized styling using Tailwind CSS and any additional global styles.

-`utils/`: Common helper functions to prevent duplication.

-`hooks/`: Custom hooks for shared logic and improved reusability.

-`contexts/`: Implements Context API for managing global state.

-`services/`: Contains modules for handling network requests and API integrations.

-`tests/`: Includes unit tests and integration tests for maintaining code quality.

## Branching Strategy
1. Main branch (`main`):
> This is the stable, production-ready code. Only fully tested and approved features should be merged here.

2. Development branch (`develop`):
* This is where all development happens. Developers should always base their work on the `develop` branch.

3. Feature branches (`feature/<feature-name>`):
Each new feature should be developed in its own branch created from `develop`. For example: git checkout -b feature/login-system dev

4. Bugfix branches (`bugfix/<bug-description>`):
If there are issues that need to be fixed, create a bugfix branch. For example: git checkout -b bugfix/fix-login-bug dev

### How to contribute
- Always create a branch for your work based on `develop`.
- Commit your changes and push the branch to the remote repository.
- Create a pull request (PR) to merge your feature/bugfix branch into `develop`.

After testing and review, the PR can be merged into `main`.

Along with the merging to the main, a new branch `release-x.x.x` has to be created along with release notes ([reference](https://github.com/BrandlyIO/brandly-parent-repository/wiki/Release-notes-template))