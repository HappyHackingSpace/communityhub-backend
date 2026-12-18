# CommunityHub Backend

[English](README.md) · Kurmancî

Backendeke modern a platforma civakê ya multi-tenant, ku bi **NestJS 11**, **TypeScript**, **PostgreSQL** û **Redis** hatiye avakirin.

## Danasîn

CommunityHub servîseke backendê ya berfireh e ji bo birêvebirina civak, klûb, kar, hevdîtin, agahdarî û têkiliyên bikarhêneran. Ew mîmariyeke domain-driven design (DDD) bi patternên CQRS, ragihandina WebSocket a rast-dem, piştgiriya multi-tenant û taybetmendiyên ewlehiyê yên berfireh bi cih tîne.

### Taybetmendiyên sereke

- **Nasname û rastkirin**: Têketina Google ya OAuth2, destûrdayîna li ser bingeha JWT bi kontrola gihîştinê ya li gorî roleyan
- **Mîmariya multi-tenant**: Îzolasyona tevahî ya tenantan bi birêvebirina kontekstê ya li ser bingeha CLS
- **Agahdariyên rast-dem**: Gatewaya WebSocket a li ser bingeha Socket.io bi rêza Bull ji bo pêvajokirina karên async
- **Birêvebirina karan**: Çerxa jiyana tevahî ya karan bi şîrove, binkar, pêvek, gamification û tomarkirina çalakiyan
- **Birêvebirina hevdîtinan**: Plankirina hevdîtinan, birêvebirina beşdaran, xalên rojevê, çavkanî û şopandina amadebûnê
- **Birêvebirina civak û klûban**: Afirandina civakê bi pejirandina rêveber, birêvebirina klûban û herikînên endamtiyê
- **Feeda çalakiyan**: Afirandina postên civakî, têkilî (ecibandin) û parzûnkirina feedê
- **Ewlehî û moderasyon**: Ragihandina bikarhêneran, moderasyona rêveberan û şiyana qedexekirina bikarhêneran
- **Belgeyên APIyê**: Belgeyên referansê yên Swagger/OpenAPI û Scalar

## Sazkirina projeyê

```bash
$ npm install
```

## Mîhenga jîngehê

### Sazkirin

1. Pelê mînak ê jîngehê kopî bike:
   ```bash
   cp .env.example .env
   ```

2. Nirxên mîhenga xwe ya herêmî di `.env` de tije bike

3. **GIRÎNG:** Qet pelên `.env` li Gitê commit neke! Ew ji aliyê `.gitignore` ve bi xweber têne paşguhkirin.

### Guherbarên jîngehê yên pêwîst

Ji bo hemû guherbarên pêwîst û danasînên wan li `.env.example` binêre.

### Çêkirina secretan

**JWT Secret:**
Secreteke nû û ewle bi vê çêke:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

**Google OAuth:**
1. Here [Google Cloud Console](https://console.cloud.google.com/)
2. Ji bo sepaneke Webê OAuth 2.0 Client IDeke nû biafirîne
3. URIyên beralîkirinê yên destûrdayî lê zêde bike (mînak `http://localhost:3000/auth/google/callback`)
4. Client ID û Client Secret li pelê xwe yê `.env` kopî bike

### Pratîkên ewlehiyê yên herî baş

- Pelên `.env` an agahiyên têketinê yên rastîn **qet li Gitê commit neke**
- Ji bo hemû servîsan (database, Redis, PgAdmin) **şîfreyên xurt û yekta** bi kar bîne
- Di productionê de secretan bi rêkûpêk biguherîne
- Di productionê de servîsên birêvebirina secretan (AWS Secrets Manager, HashiCorp Vault, hwd.) bi kar bîne
- Ji bo hemû servîs û platformên krîtîk (Google Cloud, AWS, hwd.) 2FA/MFA çalak bike

## Xebitandina sepanê

### Bi npm

```bash
# development (watch mode)
npm run start:dev

# production mode
npm run start:prod

# standard run
npm run start
```

### Bi Docker Compose

```bash
# Start all services (backend, PostgreSQL, Redis, PgAdmin)
docker-compose up -d

# Stop services
docker-compose down
```

Bigihîje sepanê li:
- **API**: http://localhost:3000
- **Belgeyên Swagger**: http://localhost:3000/api
- **Belgeyên Scalar**: http://localhost:3000/reference
- **PgAdmin**: http://localhost:5050

## Nêrîna giştî ya mîmariyê

CommunityHub mîmariyeke **Domain-Driven Design (DDD)** bi veqetandina zelal a berpirsiyariyan dişopîne:

- **Qata pêşkêşkirinê**: Controllerên REST APIyê bi piştrastkirin û destûrdayîna li ser bingeha guardan
- **Qata sepanê**: Handlerên command/query ên CQRS, DTO û rêvebirina mantiqa karsaziyê
- **Qata domainê**: Entityên sereke, value object û eventên domainê
- **Qata binesaziyê**: Repositoryên TypeORM, entegrasyonên servîsên derveyî û mantiqa domandinê

### Teknolojiyên sereke

- **Framework**: NestJS 11 bi TypeScript
- **Database**: PostgreSQL bi TypeORM, entity û migrationên ku bi xweber têne barkirin
- **Cache û rêz**: Redis bi Bull ji bo pêvajokirina karên async
- **Ragihandina rast-dem**: Socket.io bi rastkirina WebSocket a li ser bingeha JWT
- **Pergala eventan**: NestJS EventEmitter û CQRS ji bo ragihandina di navbera modulan de
- **Belgeyên APIyê**: Referansa înteraktîf a Swagger/OpenAPI û Scalar
- **Multi-tenancy**: Context Local Storage (CLS) ji bo îzolasyona tenantan

## Avahiya projeyê

```
src/
├── modules/
│   ├── iam/                 # Identity & Access Management
│   ├── notifications/       # Real-time notifications & preferences
│   ├── tasks/              # Task management & gamification
│   ├── meetings/           # Meeting scheduling & coordination
│   ├── clubs/              # Club management & membership
│   ├── communities/        # Community management & approval
│   ├── activity-feed/      # Social feed & engagement
│   └── security-moderation/ # Reporting & user banning
├── shared/                  # Shared guards, middleware, decorators
└── app.module.ts           # Root module configuration
```

## Çavkanî

- [Analîza projeyê](./project-analysis.md): Belgeyên hûrgilî yên modulan û mîmariyê
- [Belgeyên NestJS](https://docs.nestjs.com)
- [Belgeyên TypeORM](https://typeorm.io)
- [Belgeyên Socket.io](https://socket.io/docs/)
- [Belgeyên Bull Queue](https://docs.bullmq.io/)

## Test

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## Belgeyên APIyê

Gava sepan dixebite, li belgeyên APIyê li vir binêre:

- **Swagger UI**: http://localhost:3000/api
- **Referansa înteraktîf a Scalar**: http://localhost:3000/reference

API ji bo hemû endpointan belgeyên berfireh bi mînakên daxwaz/bersivê û pêdiviyên rastkirinê dihewîne.

## Lîsans

Taybet - CommunityHub Project
