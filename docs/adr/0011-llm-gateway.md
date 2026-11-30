# ADR 0011 : passerelle LLM (llama.cpp + LiteLLM) sur `sno`

Namespace `ai`, auparavant inutilisé (ADR 0010 notait encore "pas de namespace ai ni
d'Ollama sur ce cluster"). Un seul GPU (RTX 2000 Ada, 16 Gi VRAM, `gpu-operator`
déjà installé), cluster mono-nœud, aucune autre app n'utilise le GPU.

## Périmètre

* Un seul modèle local : partager la VRAM entre plusieurs modèles dégraderait les
  deux pour un usage qui ne le justifie pas (chat perso + apps internes comme Sure,
  pas de charge concurrente lourde).
* LiteLLM comme unique point d'entrée OpenAI-compatible : une seule clé/URL pour
  tous les clients (modèle local + OpenRouter), au lieu de jongler entre providers.
* Intégration de Sure (réactivation d'`ENABLE_AI_CHATS`) laissée pour un chantier
  séparé : ici, seule l'infra (llama.cpp + LiteLLM) est posée.
* Multi-utilisateur : SSO Keycloak sur l'UI LiteLLM, chaque utilisateur
  provisionné automatiquement en `internal_user` à sa première connexion
  (self-service sur sa propre clé uniquement, pas d'accès admin ni aux clés des
  autres). La master key Vault reste la seule credential `proxy_admin`. Accès par
  défaut limité au modèle local (`local-gemma`) : `openrouter/*` coûte réellement
  de l'argent, à accorder utilisateur par utilisateur si besoin.

## Moteur d'inférence : llama.cpp plutôt que vLLM

Un seul GPU personnel, pas de besoin de débit concurrent élevé : llama.cpp
(quantization GGUF flexible, serveur HTTP OpenAI-compatible intégré, image/ops
simples) l'emporte sur vLLM (pensé pour du multi-utilisateur à l'échelle, demande
des poids AWQ/GPTQ moins disponibles en 16 Gi, plus lourd à opérer).

## Modèle : Gemma 4 12B (bartowski/gemma-4-12B-it-GGUF, Q5_K_M)

Choisi après comparaison avec Ministral 3 14B et Qwen3-14B. Les benchmarks
favorables à Ministral venaient du papier de Mistral lui-même (non neutre) ; un
benchmark indépendant testant du tool-calling en écriture réelle (créer/modifier
une donnée, pas juste répondre à une question) classait Gemma 4 12B devant les
deux autres. Plus petit (~8,8 Gi en Q5_K_M contre ~9 Gi pour un 14B) : plus de
marge VRAM pour le contexte, objectif explicite ("marge pour un long contexte").

KV cache quantizé (`--cache-type-k/v q8_0`) pour doubler le contexte utilisable à
VRAM égale, `-c 65536`. Pas de garantie que le tool-calling en écriture soit fiable
à cette taille de modèle (le même benchmark montrait les trois modèles testés
échouer leurs tests d'écriture) : à vérifier concrètement avant de brancher Sure
dessus.

## UID et SCC

Export NFS neuf (pas de migration) mais même motif qu'ailleurs (ADR 0007, 0010) :
`restricted-v2` rejette un UID fixe hors de la plage du namespace, et le
`fix-permissions` a besoin de CHOWN/FOWNER. SCC `ai-anyuid-chown`, UID 1000 pour
llama.cpp et LiteLLM.

## Secrets

Secret Vault `llm-secrets` (`litellm-master-key`, `openrouter-api-key`,
`db-password`, `oidc-client-secret`), même motif que les autres apps.
`DATABASE_URL` templatée par l'ExternalSecret à partir de `db-password`, même
motif que `sure-secrets`.

## Postgres et SSO (gestion multi-utilisateur)

LiteLLM ne peut pas gérer d'utilisateurs/clés virtuelles sans base de données :
`litellm-postgres` (fresh export, même motif UID 15432 que `sure-postgres`) sert
uniquement à ça, pas aux logs de requêtes.

SSO générique OIDC (variables `GENERIC_*` de LiteLLM) sur Keycloak, client
confidentiel `litellm` à créer à la main (même motif que Sure) :
redirect URI `https://llm.tomlab.fr/sso/callback`. `default_internal_user_params`
donne le rôle `internal_user` à toute nouvelle connexion SSO — aucun mapping de
rôle Keycloak nécessaire, l'admin reste accessible uniquement via la master key.

## Réseau et DNS

`llamacpp` (le backend d'inférence) restreint aux pods `litellm` par
`NetworkPolicy`, même motif que postgres/redis ailleurs. `litellm` (le point
d'entrée) sans restriction, comme les Services web des autres apps — accessible
depuis l'Ingress et depuis d'autres namespaces (Sure, plus tard) sans câblage
supplémentaire. Exposé sur `llm.tomlab.fr`.

## Première installation

1. Keycloak : client confidentiel `litellm`, redirect URI
   `https://llm.tomlab.fr/sso/callback`.
2. Vault : `secret/llm-secrets` (`litellm-master-key`, `openrouter-api-key`,
   `db-password`, `oidc-client-secret`) + policy `llm-policy` attachée au rôle
   partagé `external-secrets` (`platform/ai/externalsecret.yaml` a les commandes
   exactes).
3. DNS : `llm.tomlab.fr`.
4. Sync. Le premier démarrage de `llamacpp` télécharge le GGUF depuis Hugging Face
   (quelques minutes selon la bande passante) avant de répondre `Healthy`.
5. Vérifier `curl https://llm.tomlab.fr/v1/chat/completions` avec la clé LiteLLM,
   sur le modèle local puis sur un modèle `openrouter/*`.
6. Vérifier la connexion via `https://llm.tomlab.fr/sso/key/generate` avec un
   compte Keycloak : doit provisionner l'utilisateur en `internal_user` et
   laisser créer sa propre clé.

## Open WebUI (front de chat)

Frontend de chat devant LiteLLM (`platform/ai/openwebui.yaml`), même namespace
`ai`. Pas une nouvelle app isolée : complète le gateway LLM existant, d'où
l'extension de cet ADR plutôt qu'un nouveau numéro.

* **Stockage** : PVC dédiée (`openwebui-data-pvc`, `/app/backend/data`, SQLite
  interne) plutôt qu'un partage de `litellm-postgres` — créer une seconde base
  dans une instance Postgres déjà initialisée demande une étape manuelle
  (`CREATE DATABASE`), alors qu'une PVC fraîche suit le même motif que
  `llm-cache-pvc`/`litellm-db-pvc`. UID 1000, même `ai-anyuid-chown` que
  litellm/llamacpp.
* **Connexion à LiteLLM** : `OPENAI_API_BASE_URL` vers
  `http://litellm.ai.svc.cluster.local:4000/v1`, avec une clé virtuelle LiteLLM
  **dédiée** (`webui-litellm-key`), pas la master key — cohérent avec le motif
  self-service de LiteLLM (ci-dessus) : cette clé reste limitée à `local-gemma`
  par défaut, exactement comme un utilisateur `internal_user` ordinaire. À créer
  à la main via `POST /key/generate` (master key) ou l'UI `llm.tomlab.fr`.
* **SSO** : Keycloak comme LiteLLM, mais client Keycloak séparé (`openwebui`,
  pas `litellm`) et login local **non désactivé** : `ENABLE_SIGNUP=false`
  (plus de nouveaux comptes locaux) mais `ENABLE_LOGIN_FORM=true`, avec un
  compte admin de bootstrap (`WEBUI_ADMIN_EMAIL`/`WEBUI_ADMIN_PASSWORD`,
  créé uniquement si aucun utilisateur n'existe encore). Évite la complexité
  d'un mapping de rôle Keycloak (`OAUTH_ROLES_CLAIM`/`OAUTH_ADMIN_ROLES`) juste
  pour obtenir un admin : les utilisateurs SSO arrivent en rôle `user` simple
  (`DEFAULT_USER_ROLE`).
* **`ENABLE_PERSISTENT_CONFIG=false`** : sans ça, Open WebUI écrit certains
  réglages (`WEBUI_URL`, `DEFAULT_USER_ROLE`, `ENABLE_LOGIN_FORM`,
  `ENABLE_SIGNUP`...) en base au premier démarrage puis ignore silencieusement
  tout changement ultérieur de ces variables d'env -- incompatible avec GitOps
  (Argo CD ne pourrait plus faire évoluer la config via le repo). Forcé à
  `false` pour que les variables d'environnement restent la seule source de
  vérité, resync après resync.
* **`wait-for-litellm`** : init container `nc`, même motif que
  `sure/web.yaml` -- évite un crash/health-check flaky si `litellm` n'est pas
  encore prêt au premier démarrage du Deployment (sync-wave 9, après
  litellm/llamacpp à l'onde 8).
* **DNS** : `chat.tomlab.fr`, Ingress à l'onde 12 (même raison que
  `litellm`/`sure`).

### Première installation (Open WebUI)

1. Keycloak : client confidentiel `openwebui`, redirect URI
   `https://chat.tomlab.fr/oauth/oidc/callback`.
2. LiteLLM : générer une clé virtuelle dédiée (`webui-litellm-key`) limitée à
   `local-gemma`, via `POST https://llm.tomlab.fr/key/generate` (master key) ou
   l'UI admin.
3. Vault : ajouter à `secret/llm-secrets` (commandes exactes dans
   `platform/ai/externalsecret.yaml`) : `webui-secret-key`,
   `webui-admin-email`, `webui-admin-password`, `webui-oidc-client-secret`,
   `webui-litellm-key`.
4. DNS : `chat.tomlab.fr`.
5. Sync, se connecter en admin de bootstrap ou via le bouton Keycloak.
