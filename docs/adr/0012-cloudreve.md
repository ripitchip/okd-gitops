# ADR 0012 : Cloudreve sur le cluster `sno`

Repris de `gitops-argocd/infrastructure/03-apps/cloudreve` sur OKD, converti en
manifests Kustomize autonomes comme les apps précédentes (ADR 0001).

## Périmètre

* Migration de données existantes (Postgres, uploads), pas une installation vierge :
  les exports `cloudreve-{data,db}` sont repris sur le TrueNAS de ce cluster
  (`10.0.40.10`, ADR 0004), aux mêmes UID que le manifeste source (13010 app,
  16446 postgres) — la source pointait sur `10.0.60.10` (ancien cluster).
* SSO Keycloak (OIDC) conservé, même motif que Sure/Immich (ADR 0007, 0010).
* Image privée `release.cloudreve.org/cloudreve/pro` (Cloudreve Pro, licence
  payante) : `imagePullSecrets` et `CR_LICENSE_KEY` conservés, construits depuis
  le même secret Vault que le reste (voir Secrets).
* Hostname : `drive.foobarbaz.fr`, conservé tel quel plutôt que renommé en
  `*.tomlab.fr` (contrairement aux simplifications DNS des ADR précédentes).

## UIDs et SCC

Même motif qu'Immich/Navidrome/Sure (ADR 0007, 0008, 0010) : `restricted-v2` (SCC
par défaut) rejette un UID fixe hors de la plage allouée au namespace, et les
exports sont déjà possédés par les UID de leur manifeste d'origine. SCC
`cloudreve-anyuid-chown` dérivée d'`anyuid`, liée via `ClusterRole` + `RoleBinding`
aux deux `ServiceAccount` qui fixent un UID : `cloudreve` (13010), `cloudreve-postgres`
(16446).

## Permissions supprimées

Le `policy.yaml` source donne au `ServiceAccount` applicatif un `ClusterRole`
`cloudreve-cluster-reader` (`get`/`list`/`watch` sur `nodes`/`namespaces`,
cluster-wide). Aucune fonctionnalité connue de Cloudreve ne le justifie, et
aucune autre app de ce repo n'a de permission cluster-wide équivalente.
Supprimé pour réduire le rayon d'exposition d'une app accessible depuis
internet ; à rajouter explicitement si une fonctionnalité précise s'avère en
avoir besoin.

## Secrets

Un seul secret Vault, comme Sure (ADR 0010) : `secret/cloudreve-secrets` regroupe
mot de passe DB, clé de licence Cloudreve Pro, client OIDC, et identifiants du
registre privé `release.cloudreve.org`.

| Secret | Clés | Source |
| --- | --- | --- |
| `cloudreve-secrets` | `db-password`, `license-key`, `oidc-client-id`, `oidc-client-secret`, `username`, `password` | Vault `secret/cloudreve-secrets` |

`ClusterSecretStore` partagé `vault-backend` (ADR 0004), pas la `SecretStore`
namespacée + son propre `ServiceAccount vault-auth` de la source : toutes les
apps de ce repo passent par le même rôle Vault `external-secrets`, avec une
policy par app.

## Réseau

`NetworkPolicy` standard (OVN-Kubernetes, pas de Cilium sur ce cluster) au lieu
des `CiliumNetworkPolicy` de la source, même choix que `sure/networkpolicy.yaml` :
seule la restriction d'accès à `cloudreve-postgres` est reprise (intention
réelle : isoler la DB). Le `baseline-network-policy.yaml` (default-deny) et les
règles d'egress (DNS, Keycloak, world/cluster) de la source sont abandonnées :
aucune autre app ici ne restreint l'egress.

Le `ServersTransport` Traefik (timeouts d'upload) n'a pas d'équivalent sur OKD
(routeur HAProxy, pas Traefik) : remplacé par l'annotation
`haproxy.router.openshift.io/timeout` sur l'Ingress/Route, même motif
qu'Immich/Navidrome (ADR 0007).

## Ordonnancement (sync-waves)

`Ingress` à l'onde 12 : l'ADR 0010 (Sure) a découvert que placer l'Ingress à
l'onde par défaut (0), avant que le `Service` backend existe, bloque Argo CD
indéfiniment (OpenShift ne convertit un Ingress en Route qu'une fois son
Service présent). `cloudreve`/`cloudreve-postgres` (SA + Service) à l'onde 7,
`cloudreve-postgres` Deployment à l'onde 8, `cloudreve` Deployment à l'onde 9
(après que postgres soit sain), Ingress à l'onde 12 — même marge de sécurité
que `sure`/`ai`.

## Première installation / migration

1. Vault : `secret/cloudreve-secrets` (`db-password` — celui déjà utilisé par le
   `cloudreve-db` existant, `license-key`, `oidc-client-id`, `oidc-client-secret`,
   `username`/`password` du registre `release.cloudreve.org`) — déjà présent si
   repris de l'installation `gitops-argocd`. Policy Vault `cloudreve-policy` à
   créer et attacher au rôle `external-secrets` existant si pas déjà fait.
2. Keycloak : client confidentiel `cloudreve`, redirect URI à confirmer contre
   l'image 4.19.1 réelle (pas testé en direct à la rédaction de cet ADR).
3. TrueNAS : exports `cloudreve-data`, `cloudreve-db` confirmés déjà copiés sous
   `/mnt/data/k8s-cluster/pvc-volumes/` sur `10.0.40.10`.
4. DNS : `drive.foobarbaz.fr`.
5. Sync. `fix-permissions` chown vers les UID déjà en place (no-op si déjà bons).
6. Se connecter sur `drive.foobarbaz.fr` pour vérifier.
