# Connectis Solutions — Site vitrine

Site vitrine WordPress pour **Connectis Solutions**, solutions IT & télécoms pour professionnels :
vidéosurveillance, téléphonie & VoIP, internet & fibre optique, matériel informatique & télécom,
abonnements, services & maintenance.

| | |
|---|---|
| **Domaine** | [connectis-solutions.fr](https://connectis-solutions.fr) — **en ligne depuis le 2026-09-25** |
| **Statut** | **Site terminé et en ligne (v1.3.0, 2026-11-03).** Il n'évolue plus que **sur demande du client** (voir « État d'avancement ») |
| **Contact** | contact@connectis-solutions.fr · 01 87 66 84 69 |
| **Hébergement** | Planet Hoster |
| **Stack** | WordPress · thème [Blocksy](https://www.blocksy.wordpress.com) + Companion · MySQL |
| **Cahier des charges** | [docs/Connectis_Solutions_Cahier_des_Charges_et_Projet_Commercial.pdf](docs/Connectis_Solutions_Cahier_des_Charges_et_Projet_Commercial.pdf) |

## Structure du dépôt

```
.
├── docs/                     Cahier des charges + dossier de projet commercial (PDF, script de génération) ; documents-commerciaux/ : bon de commande, CGV et contrats (PDF + script)
├── site-en-construction/     Ancienne page d'attente statique (archive — remplacée par le mu-plugin WordPress)
├── wp-content/                Tout ce qui est versionné côté WordPress (voir ENGINEERING.md)
│   ├── themes/blocksy/        Thème principal
│   ├── plugins/                Extensions installées (cf. tableau ci-dessous)
│   └── mu-plugins/             Contenu, SEO, administration, identité visuelle, formulaires, interrupteur de mise en ligne (voir ENGINEERING §9)
└── .github/workflows/         Pipeline de déploiement SFTP
```

> Le cœur de WordPress (`wp-admin`, `wp-includes`, `index.php`, `wp-config.php`) n'est **pas** versionné
> ici : il vit uniquement sur le serveur, installé via le panneau d'hébergement. Voir
> [docs/ENGINEERING.md](docs/ENGINEERING.md) pour le détail de cette convention et des raisons.

## Extensions installées

| Extension | Rôle |
|---|---|
| Blocksy Companion | Starter templates & fonctionnalités du thème Blocksy |
| LiteSpeed Cache | Cache & performance (compatible Planet Hoster / LiteSpeed) |
| SEOPress (`wp-seopress`) | Référencement (SEO) |
| SureMail | Fiabilité de l'envoi d'e-mails (formulaires, notifications) |
| WP Armour — Honeypot Anti Spam | Anti-spam sur les formulaires |
| Contact Form 7 | Formulaires de devis, contact et candidature (avec dépôt de CV) |
| MCP Adapter | Expose les *abilities* WordPress comme outils MCP (pilotage par un agent IA, authentifié) |
| Abilities API | Successeur maintenu de « WordPress Feature API », expose les fonctionnalités du site pour un pilotage structuré (base d'une future intégration MCP) |
| WordPress Feature API | Version 0.1.8 d'Automattic (installée à la demande) : expose les fonctionnalités du site aux agents IA via l'API REST, authentification requise (`/wp/v2/features` → 401 en anonyme). Le projet annonce son remplacement par l'Abilities API ci-dessus. |

## Déploiement

Le déploiement se fait via **GitHub Actions → SFTP**, sans qu'aucun identifiant ne transite en clair :
les secrets (`SFTP_SERVER`, `SFTP_USERNAME`, `SFTP_PASSWORD`, `SFTP_PORT`, `SFTP_REMOTE_PATH`) sont
stockés côté GitHub (*Settings → Secrets and variables → Actions*).

- Tout push sur `main` touchant `wp-content/**` déclenche `.github/workflows/deploy-wp-content.yml`
  (synchronisation **incrémentale** via `lftp mirror` : nouveaux fichiers, extensions dont la taille change, et `mu-plugins/` toujours en entier).
- Déclenchement manuel possible : `gh workflow run deploy-wp-content.yml` (essai à blanc ; ajouter `-f essai=false` pour envoyer).

Détails complets, conventions et leçons apprises : **[docs/ENGINEERING.md](docs/ENGINEERING.md)**.

## Suivi de projet

Historique daté des changements : **[CHANGELOG.md](CHANGELOG.md)**.

### Ce qui est livré (v1.3.0)

- **Site public** en thème sombre aux couleurs du logo : 15 pages (accueil, Solutions + 7 offres dont Bureautique & impression, Notre expertise,
  Devis & Contact, Recrutement, mentions légales, CGV, confidentialité), en-tête avec logo horizontal, menu hamburger centré (logo cliquable,
  bouton « Devis & Contact »), pied de page avec coordonnées (adresse, téléphone, e-mail) et liens légaux, bouton « Appeler » sur mobile,
  animations douces avec filet de sécurité.
- **Message** : informatique, vidéosurveillance, téléphonie et bureautique pour les professionnels ; devis détaillé et solutions de
  financement en location auprès de partenaires financiers (sans citer de loueur).
- **Formulaires** (devis en 3 étapes, contact, candidature avec CV), consentement RGPD, anti-spam WP Armour,
  e-mails via SureMail — **devis testé en conditions réelles**.
- **Mentions et conditions** : identité légale dans les mentions légales (SIREN, SIRET, RCS, capital, TVA, téléphone), pas ailleurs (le site ne se justifie pas) ;
  CGV (19 articles) + **annexe « Conditions générales des contrats de service »** (12 articles) et mentions légales (9 sections) rédigées.
- **Documents commerciaux** (`docs/documents-commerciaux/`) : bon de commande, CGV, contrats de service et mandat SEPA en PDF remplissable, générés
  depuis le texte du site (une seule source).
- **Référencement** : titre, description et mot-clé cible par page, plan du site (`/sitemaps.xml`), image de partage,
  données structurées (entreprise locale, fil d'Ariane, services), un seul H1 par page. Google Search Console connectée
  via Site Kit.
- **Administration** : commentaires fermés, comptes non énumérables, en-têtes de sécurité, barre d'administration
  réservée aux administrateurs, tableau de bord épuré, page de connexion à l'image du site, purge automatique du cache
  après chaque déploiement.
- **Performance** : cache de page LiteSpeed purgé à chaque déploiement, cache navigateur (30 jours), minification
  HTML/CSS/JS, images WebP, Brotli, OPcache, cache d'objet Redis (socket NOC).
- **Ingénierie** : contenu, SEO et réglages **versionnés dans Git** (mu-plugins), déploiement incrémental
  (≈ 2 min), interrupteur de mise en ligne, endpoint de diagnostic `/wp-json/connectis/v1/status`.

### État d'avancement

- [x] Cahier des charges validé
- [x] Dépôt GitHub + pipeline de déploiement SFTP incrémental
- [x] Hébergement + WordPress installés (Planet Hoster) ; thème Blocksy et extensions actifs
- [x] Charte graphique, pages, formulaires, textes légaux, SEO, durcissement
- [x] **Mise en ligne** (2026-09-25) — v1.0.0, v1.1.0, v1.2.0 (performance)
- [x] Google Search Console (Site Kit) ; plan du site envoyé
- [x] Formulaire de devis vérifié (SureMail)
- [x] Performance : cache de page + navigateur, minification, WebP, Brotli, OPcache, cache d'objet Redis
- [x] Numéro de TVA confirmé ; CGV et mentions légales relues par un avocat
- [x] Extensions inactives de l'hébergeur supprimées ; « Sign in with Google » (Site Kit) désactivé
- [x] Signalement du faux positif « Site dangereux » déposé ; fiche Google Business Profile créée
- [x] Mot de passe d'application « Claude MCP » : **conservé** (décision du client) ; procédure de rotation documentée (ENGINEERING §6)
- [ ] Alerte Chrome sur `wp-admin` : vérifier sa disparition (24 à 72 h)
- [ ] Vraies photos de l'équipe et des chantiers
- [x] Numéro de téléphone **01 87 66 84 69** affiché (Devis & Contact, mentions légales, données structurées, pied de page ; bouton « Appeler » sur mobile, rien dans l'en-tête sur ordinateur : choix voulu, l'en-tête reste minimaliste)
- [x] Offre **Bureautique & impression** ajoutée le 2026-11-02 : page, 4e carte d'accueil, menu, formulaire de devis, SEO, CGV ; bloc « entreprise vérifiable » retiré
- [x] Conditions des contrats de service en ligne (annexe CGV) et PDF des documents commerciaux (2026-11-03), accord du client reçu
- [x] **Site terminé : v1.3.0 (2026-11-03).** Plus de chantier en cours ; **évolutions uniquement à la demande du client**
- [ ] Ouverts, non bloquants : vraie photo d'un appareil de bureautique ; objet social et code APE à faire confirmer par le comptable ; relecture par un
      avocat de l'annexe « contrats de service » (art. 8.2, 9, 10.2) et des CGV art. 10.4 / 13.4 ; identifiant créancier SEPA (ICS) à renseigner sur le mandat
