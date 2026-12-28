# Developer guide

### DEVELOPER DOCS: 

*Development tools: Microsoft Visual Studio Code; NextJS, TailwindCSS, TypeScript, PostgresQL, Timescale DB, PostGIS, Upstash Redis, Drizzle ORM.

* Landing page was created using Next.js with TailwindCSS and TypeScript for styling. Universal styles have been applied to meet WCAG AA standards. For the backend, a file structure was established with 2 groups to differentiate between the website and web app. This is shown using () in the naming of folders for organizational purposes.
* Components and other TSX styling are shown in PascalCase, with the  database using snake_case. 
* Configs for auth have been started, the .env.local file is being used to handle environmental variables as well as backend API keys. Additional API calls are being routed through the api folder in the project and the Golang server. **NOTE: Env files are NOT public and are shared privately between contributors**
* Backend Server has been done in Golang, which interacts as the port for the web application to interact with the devices and send data packets for the web app to process and serve to the end user. Recharts, a Next.js library, handles the visualization of the data in chart and card form.
* The embedded system will be written in C/C++ and flashed onto the physical device memory.
* Automated testing for frontend and backend is handled using V-test. Code Rabbit and Dependabot tests are shown on GitHub. Playwright testing is shown in the test_suite folder in the GitHub repository. 

HOW TO OBTAIN SOURCE CODE: This is shared through GitHub and downloading dependencies. To know which ones are to be downloaded, please refer to the project package.json file and run the command **"npm ci"**. This reads the package.json and package-lock.json and does a **c**lean **i**nstall. Do this instead of the general "npm install" as that will be much cleaner to work with for CI/CD pipelining.


Planned Directory Structure: As mentioned in the developer docs.
How to Build/Test: See Getting Started at the bottom of this Readme file.
How to release a version: Go to GitHub releases, draft a new release. This will create a new version to be tracked.
Bug tracker (See Issues in GitHub): Next.js Bugs/ Warnings

DEBUG CONSOLE: Is provided as an optional settings option on the dashboard, which can be used to troubleshoot hardware connections and
data pipelines with the hardware device.


## Getting Started
__________________________________________________


To run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
