# Node.js sur un cloud souverain

Express, Fastify, NestJS, Next.js : l’écosystème Node.js fait tourner une bonne part des API et des fronts modernes. Sur Outscale ou OVHcloud, bige-ops le pose en mono-VM, en multi-VM derrière un LBU ou sur OKS, et lit tes dépôts pour trouver les pages et les API accessibles sans connexion, et les bibliothèques qui ont une faille connue.

**En bref.** Runtime nodejs dans bige-ops : API sur le port 3001, front sur le 3000, 512 MiB par service par défaut. C’est le langage que bige-ops analyse le plus en détail : routes de huit frameworks back, failles côté navigateur (React, Vue, Svelte) et bibliothèques npm comparées aux failles connues.

## Frameworks et bibliothèques

- **Express** : Le socle minimaliste de l’écosystème : middlewares, app.get(), router.route(). bige-ops repère les routes déclarées sur app et router, y compris en TypeScript ; les réponses qui renvoient telles quelles les données envoyées par l’utilisateur sont transmises à l’audit approfondi. ([doc](https://expressjs.com/) · [OpenCVE](https://app.opencve.io/cve/?vendor=openjsf&product=express))
- **Fastify** : Le framework orienté performance et schémas JSON. Routes courtes (fastify.get), .route({ url, method }) et préfixes de plugins (register(plugin, { prefix })) sont détectés ; preHandler et onRequest comptent comme une vérification de connexion. ([doc](https://fastify.dev/docs/latest/) · [OpenCVE](https://app.opencve.io/cve/?vendor=fastify&product=fastify))
- **Hono** : Léger, standard Web, multi-runtime. app.get(), app.on(['GET','POST'], path) et basePath() sont lus. ([doc](https://hono.dev/docs/) · [OpenCVE](https://app.opencve.io/cve/?vendor=hono&product=hono))
- **Koa** : Le successeur minimaliste d’Express, tout en middlewares async ; ses routeurs (router.get()) sont détectés. ([doc](https://koajs.com/) · [OpenCVE](https://app.opencve.io/cve/?vendor=koajs&product=koa))
- **LoopBack** : Framework d’API orienté OpenAPI. Les décorateurs LoopBack 4 (@get, @post, @operation) deviennent des routes. ([doc](https://loopback.io/doc/en/lb4/) · [OpenCVE](https://app.opencve.io/cve/?vendor=ibm&product=loopback))
- **NestJS** : L’architecture modulaire et typée des équipes produit. @Controller() donne le préfixe, @Get() / @Post() les routes ; @UseGuards() marque une route protégée (connexion exigée), @Public une route ouverte à tous, et un contrôleur sans guard visible ressort pour l’audit. ([doc](https://docs.nestjs.com/) · [OpenCVE](https://app.opencve.io/cve/?vendor=nestjs&product=nest))
- **Next.js** : Le framework React full-stack. Les route handlers (app/**/route.ts) et les routes pages/api sont lus depuis l’arborescence ; une route API Next.js est marquée « à vérifier » : à toi de confirmer qu’elle exige une connexion. ([doc](https://nextjs.org/docs) · [OpenCVE](https://app.opencve.io/cve/?vendor=vercel&product=next.js))
- **tRPC** : Des API typées de bout en bout sans schéma séparé. Les routeurs tRPC sont lus ; protectedProcedure et publicProcedure disent qui est protégé. ([doc](https://trpc.io/docs) · [OpenCVE](https://app.opencve.io/cve/?vendor=trpc&product=trpc))
- **React, Vue, Svelte** : Côté front, bige-ops cherche le code injecté qui s’exécute dans le navigateur de tes utilisateurs (XSS) : dangerouslySetInnerHTML (React, Next.js), v-html (Vue), {@html} (Svelte) et les affectations innerHTML. Docs : Vue, Svelte. ([doc](https://react.dev/) · [OpenCVE](https://app.opencve.io/cve/?vendor=facebook&product=react) · [OpenCVE](https://app.opencve.io/cve/?vendor=vuejs&product=vue) · [OpenCVE](https://app.opencve.io/cve/?vendor=svelte&product=svelte))

## Sur un cloud souverain avec bige-ops

Dans bige-ops, le runtime nodejs donne une API sur le port 3001 et un front sur le 3000 (512 MiB chacun), construits depuis le Dockerfile de ton dépôt. Le front peut être une SPA servie par Node (--web spa), le même runtime que l’API (--web same, typique de Next.js) ou absent.

- `single-vm` : une VM publique, apps + bases en Docker Compose (prototype, démo).
- `multi-vm` : VM app derrière un LBU, une VM privée par base, NAT pour la sortie (production lisible).
- `oks` : cluster OKS, un Deployment par service, Service LoadBalancer → LBU (scale, microservices, HPA).

**Sur OVHcloud**, en bêta, les mêmes topologies passent par des instances Public Cloud, un réseau privé avec passerelle, un Load Balancer ou Managed Kubernetes ; la recette sur un compte réel reste à faire. **Sur Scaleway**, à venir, elles s’appuieront sur Instances et Kubernetes Kapsule. La simulation et le test en local ne dépendent d’aucun cloud. [Comparer les trois clouds souverains](https://bige.dev/pourquoi-outscale.html)

```
bige-ops add layout custom --runtime nodejs --web same --worker \
  --db postgres --db redis --topology multi-vm --lbu
bige-ops estimate --json
```

## Ce que bige-ops vérifie dans ton code Node.js

Des failles, il y en aura toujours : l’important est de voir d’abord celles qui sont exposées. Sans clé ni IA (le « mode direct »), bige-ops lit le code JavaScript et TypeScript de tes dépôts sur ton poste :

- **Pages et API exposées** : routes Express, Fastify, Hono, Koa, LoopBack, NestJS, Next.js, tRPC ; une route marquée publique, ou sensible (/admin, /account, /payment, /billing…) sans vérification de connexion visible, ressort comme « page ou API accessible sans être connecté ».
- **Erreurs classiques** : mots de passe ou clés écrits en clair dans le code, exécution de commandes construites avec des données externes, requête à la base construite avec ce que tape l’utilisateur (injection SQL), API ouverte à n’importe quel site, vérification des certificats HTTPS désactivée, code injecté qui s’exécute dans le navigateur de tes utilisateurs (XSS), redirection vers n’importe quel site, lecture de fichiers hors du dossier prévu.
- **Bibliothèques npm** : comparées à la base publique des failles connues des bibliothèques open source ([OSV](https://osv.dev/)).
- **Ta stack** : avec ta clé OpenCVE, l’image `node` est comparée aux failles connues du registre mondial des vulnérabilités (CVE) : [Node.js sur OpenCVE](https://app.opencve.io/cve/?vendor=nodejs&product=node.js).

Tout est ensuite classé par urgence : ce qui est exposé à Internet d’abord. Pourquoi le refaire toi-même ? C’est chez toi, sur ton poste, et c’est gratuit. En option, l’audit approfondi de bige-ops advanced relit ces pistes avec ta propre clé d’IA, écarte les fausses alertes et classe chaque faille par type, selon le catalogue de référence (CWE). Méthode complète : [ce que bige-ops vérifie](https://bige.dev/stacks.html#verifications).

## Bases de données

- **PostgreSQL** : Prisma, TypeORM, Drizzle ; Prisma est le plus courant avec NestJS. [OpenCVE](https://app.opencve.io/cve/?vendor=postgresql&product=postgresql) — [Next.js + NestJS + PostgreSQL + Redis + OOS](https://bige.dev/stack-nextjs-nestjs-postgresql-redis.html)
- **MongoDB** : le duo historique avec Mongoose. [OpenCVE](https://app.opencve.io/cve/?vendor=mongodb&product=mongodb) — [Express + MongoDB + Redis + BullMQ sur OKS](https://bige.dev/stack-express-mongodb-redis-oks.html)
- **Redis** : cache, sessions et files BullMQ. [OpenCVE](https://app.opencve.io/cve/?vendor=redis&product=redis) — [Express + MongoDB + Redis + BullMQ sur OKS](https://bige.dev/stack-express-mongodb-redis-oks.html)
- **MySQL / MariaDB** : Prisma, Sequelize, Knex. [OpenCVE](https://app.opencve.io/cve/?vendor=oracle&product=mysql)

Jamais de base exposée à Internet : subnet privé + security group au CIDR du Net (multi-VM), Service interne (OKS).

## Versions à épingler

En production, Node.js recommande une version LTS : aujourd’hui Node.js 24 (LTS active) ou 22 (LTS de maintenance) ; Node.js 26 est en phase Current et Node.js 20 n’est plus maintenu. Épingle la majeure dans ton Dockerfile (FROM node:24-alpine) plutôt que node:latest. Calendrier : versions de Node.js · Failles connues du runtime : Node.js sur OpenCVE.

## OpenCVE, la source des failles connues

bige-ops s’appuie sur [OpenCVE](https://www.opencve.io/) : les failles publiées dans le registre mondial des vulnérabilités (CVE) et ses sources (NVD, MITRE, liste KEV des failles déjà exploitées tenue par la CISA…), avec leur note de gravité sur 10 (CVSS) et leur probabilité d’être exploitées (EPSS), rangées par éditeur et produit ([explorateur](https://app.opencve.io/)). Projet open source, code et communauté sur [GitHub](https://github.com/opencve/opencve), installable chez toi. Merci à ses mainteneurs et contributeurs.

## Stacks de référence

- [Next.js + NestJS + PostgreSQL + Redis + OOS](https://bige.dev/stack-nextjs-nestjs-postgresql-redis.html)
- [Express + MongoDB + Redis + BullMQ sur OKS](https://bige.dev/stack-express-mongodb-redis-oks.html)

Docs : [Node.js API](https://nodejs.org/docs/latest/api/) · [Express](https://expressjs.com/) · [Fastify](https://fastify.dev/docs/latest/) · [NestJS](https://docs.nestjs.com/) · [Next.js](https://nextjs.org/docs) · [tRPC](https://trpc.io/docs) · [BullMQ](https://docs.bullmq.io/) · [OSV](https://osv.dev/)

HTML : [lang-nodejs.html](https://bige.dev/lang-nodejs.html)
