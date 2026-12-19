# Astro Starter Kit: Basics

## Repository and Netlify setup

The site repository is `SouthardHomesLLC/mckee-auction-services`, with production
on `main`. Connect the existing Netlify site to this repository and retain its
environment variables. Keystatic's GitHub App must have access to this repository
for the auction editor to save changes. If the existing app belongs to the old
repository owner, configure an app you control and update the corresponding
Keystatic environment variables in Netlify.

## Seller form email delivery

The seller form in `src/components/seller-form.astro` posts directly to
FormSubmit, which emails `rkee40@aol.com`. Netlify does not send these emails.

- FormSubmit requires activation from the recipient's inbox. After deploying,
  submit the live form and complete FormSubmit's verification. Ron must open
  the activation email in AOL and confirm the form if it is not already active.
- Check AOL's spam folder for activation and submission emails. Mark legitimate
  FormSubmit emails as not spam. The submission subject is
  `Seller Submission from Website`.
- Keep FormSubmit's default CAPTCHA enabled; disabling it can trigger the
  provider's delivery restrictions. The form uses FormSubmit's default
  confirmation page, so no custom thank-you redirect is required.
- A successful local build does not verify inbox delivery. Confirm a clearly
  labeled test submission arrives after deployment and activation.
- FormSubmit says unactivated submissions are retained for 30 days and sent
  after activation. Check promptly if customer inquiries are missing.

Provider documentation: https://formsubmit.co/documentation and
https://formsubmit.co/help.

```sh
npm create astro@latest -- --template basics
```

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/withastro/astro/tree/latest/examples/basics)
[![Open with CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/withastro/astro/tree/latest/examples/basics)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/withastro/astro?devcontainer_path=.devcontainer/basics/devcontainer.json)

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

![just-the-basics](https://github.com/withastro/astro/assets/2244813/a0a5533c-a856-4198-8470-2d67b1d7c554)

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
