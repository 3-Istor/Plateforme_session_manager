# 3istor Sessions

Plateforme de planification de sessions de travail pour une petite équipe. Un membre sélectionne les participants et la durée, l'application propose les créneaux où tout le monde est disponible, puis le manager accepte ou refuse la demande. Chaque membre peut aussi demander un créneau forcé en voyant quels membres sont occupés ; seul un manager peut accepter ou refuser cette demande. La durée peut être choisie parmi les raccourcis (dont 15 minutes) ou saisie en minutes/heures, de 15 minutes à 8 heures à la minute près. Les départs proposés sont espacés de 15 minutes. Une page de nombres de retards, visible par toute l'équipe et modifiable uniquement par le manager, complète le suivi.

## Choix d'un créneau

La réservation présente une grille hebdomadaire (08:00–21:00, heure de Paris), avec les périodes occupées et les noms des participants concernés. Les occupations des agendas collectifs sont signalées sans détails d'événements. Les créneaux proposés à droite et les départs sélectionnables dans la grille restent entièrement libres en mode normal ; le mode forcé doit être activé explicitement pour choisir un conflit, toujours soumis au manager. Le bloc « Votre session » montre la position et la durée exactes de la sélection.

Les vues Jour/Semaine, le changement de date ou de durée et l'actualisation sont disponibles. Sur mobile, une barre de jours accompagne la grille d'une seule journée. L'API `/api/availability/calendar` lit les calendriers une fois pour la semaine, fusionne les occupations Google/base de données et ne renvoie jamais de titre, de description ou d'identifiant d'événement personnel. Les disponibilités sont toujours revérifiées à l'envoi et à l'acceptation.

## Démarrage local

Prérequis : Node 20.19+ et Python 3.11+.

```bash
cp .env.example .env
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements-dev.txt
cd frontend && npm install && cd ..
```

Dans deux terminaux :

```bash
source .venv/bin/activate
uvicorn backend.app.main:app --reload --port 8000
```

```bash
cd frontend
npm run dev
```

Ouvrez http://localhost:5173. En `AUTH_MODE=demo`, utilisez le sélecteur d'identité dans la barre latérale. Le manager défini par `MANAGER_EMAIL` voit les actions d'acceptation et de refus.

## Connexion Google Calendar

Cette intégration fonctionne avec des comptes Gmail personnels : aucun Google Workspace, Google Group ou compte de service n'est nécessaire.

1. Activez **Google Calendar API** dans un projet Google Cloud.
2. Configurez Google Auth Platform en audience **External**, statut **Testing**, puis ajoutez chaque adresse de `TEAM_MEMBERS` comme utilisateur test.
3. Dans **Data Access**, ajoutez les scopes `calendar.freebusy` et `calendar.events`. Le second est demandé uniquement au manager afin d'écrire dans l'agenda partagé 3-ISTOR.
4. Créez un client OAuth **Web application**.
5. Ajoutez `http://localhost:5173` aux origines JavaScript autorisées.
6. Ajoutez `http://localhost:8000/api/google/calendar/callback` aux URI de redirection autorisés.
7. Copiez le Client ID et le Client Secret dans `.env`, puis utilisez `AUTH_MODE=google`.

```env
APP_ENV=development
APP_SECRET=replace-with-a-long-random-value
AUTH_MODE=google
FRONTEND_URL=http://localhost:5173
ALLOWED_HOSTS=localhost,127.0.0.1
SESSION_TTL_MINUTES=480

MANAGER_EMAIL=brianperret.pro@gmail.com
TEAM_MEMBERS=manager@gmail.com,membre@gmail.com

GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
GOOGLE_REDIRECT_URI=http://localhost:8000/api/google/calendar/callback
GOOGLE_TARGET_CALENDAR_ID=913d31d1666fcfd7a8ad0c6447679a0ceafdbff55a20adb5a2dea1f655f39c92@group.calendar.google.com
GOOGLE_AVAILABILITY_CALENDAR_IDS=
```

Après sa connexion Google, chaque membre clique sur **Connecter mon agenda**. Un membre accorde uniquement le scope `calendar.freebusy`. Le manager accorde ce scope et `calendar.events`, utilisé exclusivement pour créer les sessions validées dans l'agenda configuré. Les refresh tokens sont chiffrés en base avec une clé dérivée de `APP_SECRET`.

`GOOGLE_TARGET_CALENDAR_ID` utilise par défaut **Agenda 3-ISTOR** (`913d31d1666fcfd7a8ad0c6447679a0ceafdbff55a20adb5a2dea1f655f39c92@group.calendar.google.com`), même si la variable est absente ou vide dans un ancien déploiement Argo CD. Une valeur explicite non vide remplace ce défaut. L'application ne crée jamais d'agenda secondaire. Le manager en poste doit avoir le droit de modifier les événements de la cible, directement ou via le groupe auquel l'agenda est partagé. Lors de la connexion, l'application vérifie que le rôle renvoyé par Google est bien `writer` ou `owner` sur cet agenda exact. Après un transfert du rôle, le nouveau manager connecte son compte Google avec ces droits. Il doit aussi pouvoir lire les disponibilités des agendas collectifs.

Le calcul des disponibilités appelle exclusivement l'endpoint Google FreeBusy : aucun titre, description, participant ou détail d'un événement personnel n'est demandé. La recherche normale renvoie seulement les créneaux entièrement libres. La recherche forcée est accessible à tous les membres connectés et indique les participants occupés sans révéler les détails de leurs événements. Ces identités sont masquées dans la vue des autres membres. Lors de l'acceptation, l'API revérifie le créneau ; si les conflits d'une demande forcée ont changé, elle demande une nouvelle confirmation. Elle crée ensuite un événement unique dans Agenda 3-ISTOR, ajoute les participants comme invités et utilise `sendUpdates=all`. L'identifiant stable empêche les doublons en cas de nouvelle tentative.

Pour qu'un ou plusieurs agendas collectifs bloquent aussi les créneaux de toute l'équipe, ajoutez leurs identifiants dans `GOOGLE_AVAILABILITY_CALENDAR_IDS`, séparés par des virgules. L'application consulte uniquement leurs périodes libre/occupé avec l'autorisation d'un membre et ne crée, ne modifie ni ne supprime aucun événement dans ces agendas.

## Sécurité et production

- `MANAGER_EMAIL` définit le manager initial, Brian par défaut. Les membres demandent le rôle depuis **Mon profil**. Le manager en poste peut refuser la demande ou transférer son rôle au demandeur. Le transfert est enregistré en base et le serveur relit les droits à chaque requête.
- Le jeton d'identité Google est échangé une seule fois côté serveur. Il n'est jamais conservé dans `localStorage` ou `sessionStorage`.
- La session utilise un jeton aléatoire dont seul le hash est stocké en base. En production, le cookie est `HttpOnly`, `Secure`, `SameSite=Lax` et préfixé `__Host-`.
- Les mutations provenant d'une origine différente de `FRONTEND_URL` sont refusées en production.
- Les réponses API privées ne sont pas mises en cache et incluent des en-têtes de sécurité. La documentation interactive de l'API est désactivée en production.
- Le mode démo, HTTP, les secrets faibles, les hôtes ouverts et les identités d'équipe d'exemple sont refusés automatiquement si `APP_ENV=production`.
- Les entrées sont validées côté API, les conflits normaux sont revérifiés au moment de l'envoi et de l'acceptation. Chaque membre peut soumettre une demande marquée comme forcée, y compris pour modifier sa session ; seul un manager peut l'accepter après examen des conflits.
- Pour plusieurs instances, remplacez SQLite par PostgreSQL via `DATABASE_URL`.
- Les notifications in-app sont toujours créées. L'e-mail au manager est envoyé si les variables SMTP sont configurées.

### Variables minimales de production

Générez `APP_SECRET` une seule fois et conservez-le dans le gestionnaire de secrets du cloud :

```bash
openssl rand -hex 32
```

Exemple à adapter à votre domaine :

```env
APP_ENV=production
APP_SECRET=valeur-aleatoire-de-64-caracteres
AUTH_MODE=google
SESSION_TTL_MINUTES=480

FRONTEND_URL=https://sessions.example.com
ALLOWED_HOSTS=sessions.example.com
DATABASE_URL=sqlite:////app/data/worksession.db

GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
GOOGLE_REDIRECT_URI=https://sessions.example.com/api/google/calendar/callback
GOOGLE_TARGET_CALENDAR_ID=913d31d1666fcfd7a8ad0c6447679a0ceafdbff55a20adb5a2dea1f655f39c92@group.calendar.google.com
GOOGLE_AVAILABILITY_CALENDAR_IDS=agenda-collectif@example.com

MANAGER_EMAIL=brianperret.pro@gmail.com
TEAM_MEMBERS=manager@gmail.com,membre@gmail.com
```

### Déploiement Helm et persistance

Le chart active par défaut un volume persistant monté dans `/app/data`, conserve une seule réplique et utilise une stratégie `Recreate`. Cela protège la base SQLite contre la perte au redémarrage et évite que deux pods écrivent simultanément dans le même fichier. Le Secret nommé par `existingSecret` doit fournir au minimum `APP_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` et `TEAM_MEMBERS`. Le chart définit `MANAGER_EMAIL` dans `env`.

Pour utiliser PostgreSQL, désactivez `persistence.enabled`, fournissez `DATABASE_URL` dans ce Secret, puis une stratégie multi-instance et un verrouillage transactionnel adaptés peuvent être mis en place. Ne désactivez pas la persistance en conservant la valeur SQLite embarquée : les sessions, connexions Calendar et nombres de retards seraient perdus au prochain déploiement.

Le frontend et `/api` doivent idéalement être exposés sous le même domaine via un reverse proxy. Celui-ci doit :

- rediriger HTTP vers HTTPS ;
- transmettre correctement le protocole HTTPS à Uvicorn ;
- limiter le débit global et la taille des requêtes ;
- ajouter une politique CSP adaptée à Google Identity Services ;
- ne jamais exposer `.env`, SQLite, les sauvegardes ou les logs ;
- chiffrer les sauvegardes et restreindre leur accès.

En production, n'utilisez jamais `--reload`. Limitez `--forwarded-allow-ips` uniquement aux adresses du proxy de confiance. Le compte système exécutant l'application doit être le seul à pouvoir lire les secrets (`chmod 600 .env` si un fichier `.env` est utilisé).

## Tests

Notifications Discord optionnelles : voir [les instructions Vault et Kubernetes](docs/discord-infra.md). Configurer `DISCORD_WEBHOOK_URL` pour publier les demandes et actualiser leur statut dans le même message. Sans cette variable, l’intégration est désactivée.

```bash
pytest backend/tests
pip-audit -r backend/requirements.txt
cd frontend && npm run build
npm audit
```
