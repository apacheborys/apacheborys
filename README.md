# Hi, I'm Borys 👋

I'm a **Senior Backend Engineer** with **10+ years of experience** designing, building, and evolving backend systems, primarily with **PHP and Symfony**. My work spans hands-on engineering, system architecture, complex integrations, and technical leadership.

I enjoy building reliable services, integrating systems, and turning complex infrastructure problems into maintainable tools. My open-source interests include **identity and access management**, **messaging and distributed systems**, and **developer tooling**.

## Currently building: a Keycloak migration toolkit for PHP

A family of open-source packages that moves the users of an existing PHP application to Keycloak without a password reset. Your application keeps its users, Keycloak takes over sign-in, and both stay in sync.

- **Users keep their passwords.** Existing password hashes are exported as they are. At each user's first login, Keycloak verifies the old hash and replaces it with its own.
- **The application trusts Keycloak tokens.** API requests are authenticated with Keycloak access tokens, and each token resolves to the local user. Signing keys are cached, with a bounded refresh.
- **Changes come back as events.** User changes made in Keycloak reach the application as signed webhooks through an outbox, or through AWS SQS or GCP Pub/Sub. A catch-up reads anything missed.
- **One core, several frameworks.** Symfony, Laravel and Yii3 are supported, and a generic PSR-15 middleware covers other PSR-15 stacks (Mezzio, Slim).

| Package | What it is |
|---|---|
| [keycloak-php-client](https://github.com/apacheborys/keycloak-php-client) | Framework-agnostic PHP client: users, roles, user profile, OIDC, JWT verification, event feed and webhook signatures |
| [keycloak-bridge-core](https://github.com/apacheborys/keycloak-bridge-core) | Framework-free core shared by the bridges: user mapping, profile bootstrap, JWT acceptance, events |
| [symfony-keycloak-bundle](https://github.com/apacheborys/symfony-keycloak-bundle) | Symfony bundle: Security authenticator, Doctrine user mapping, password export, events |
| [laravel-keycloak-bridge](https://github.com/apacheborys/laravel-keycloak-bridge) | Laravel bridge: `keycloak` guard, Eloquent user mapping, Artisan commands, events |
| [yii3-keycloak-bridge](https://github.com/apacheborys/yii3-keycloak-bridge) | Yii3 bridge: `yiisoft/config` and DI, PSR-15 authentication, console commands, events |
| [keycloak-psr15-middleware](https://github.com/apacheborys/keycloak-psr15-middleware) | PSR-15 middleware and webhook handler for any PSR-15 stack |
| [keycloak-legacy-password-hash-provider-extension](https://github.com/apacheborys/keycloak-legacy-password-hash-provider-extension) | Keycloak (Java) extension: verify-only providers for PHP and Symfony hashes (bcrypt, argon2, PBKDF2, message digest, MD5) |
| [keycloak-event-delivery](https://github.com/apacheborys/keycloak-event-delivery) | Keycloak (Java) extension: user and admin events as signed webhooks, SQS or Pub/Sub messages, through an outbox |
| [keycloak-cluster](https://github.com/apacheborys/keycloak-cluster) | The reproducible stand: two Keycloak nodes, PostgreSQL, and Symfony, Laravel and Yii3 apps that run every flow end to end. Also holds the architecture decisions and the roadmap |

Releases are published as GitHub tags; the packages are not on Packagist yet.

## Technologies & interests

**Core stack:** PHP 8.x, Symfony, Laravel, Doctrine, PostgreSQL, MySQL, Docker, Redis, RabbitMQ

**Integration & security:** REST APIs, asynchronous processing, OAuth 2.0, OpenID Connect, JWT, Keycloak (including Java extensions)

**Also exploring:** AMQP 1.0 interoperability, message delivery semantics, and transport abstractions.

## Collaboration

I'm interested in practical engineering challenges and thoughtful open-source collaboration, particularly around PHP infrastructure, identity, and messaging.

Feel free to reach out through GitHub issues or discussions in the relevant repositories.
