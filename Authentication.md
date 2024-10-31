Goal: A simple login system.

Why:

1. We need to ensure that only people we authorize can run the add-in (e.g., the Microsoft app store reviewers).
2. We need to link logs to people for debrief interviews.
3. We want to avoid maintaining our own password database (i.e., federated auth is ideal).

## auth0

The work is split over two branches:

- the `auth0` branch addresses the restrictions of the Word dialog API, e.g., using a popup.jsx. See https://github.com/AIToolsLab/writing-tools/blob/auth0/add-in/src/pages/login/index.tsx -- but it doesn't use the React client library, and incorrectly handles the access tokens (i.e., backend doesn't work)
- the `dev` branch uses the React client library to do the right thing regarding access tokens, but doesn't actually play right by the restrictions of the Word dialog API. https://github.com/AIToolsLab/writing-tools/commit/6bc14bc3885ef188d74ffb58838d2441ae490964

## Microsoft Entra (MSAL)

[Enable SSO in an Office Add-in using nested app authentication - Office Add-ins | Microsoft Learn](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in)

- https://github.com/OfficeDev/Office-Add-in-samples/blob/main/Samples/auth/Office-Add-in-Microsoft-Graph-React/utilities/office-apis-helpers.ts#L38
- https://techcommunity.microsoft.com/t5/microsoft-entra-blog/microsoft-entra-external-id-public-preview-developer-centric/ba-p/3823766
- https://learn.microsoft.com/en-us/entra/identity-platform/msal-acquire-cache-tokens
- https://www.npmjs.com/package/@azure/msal-react
- https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-react/docs/getting-started.md
- [Quickstart - Add app authentication to a web app - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/scenario-secure-app-authentication-app-service?tabs=workforce-configuration)
