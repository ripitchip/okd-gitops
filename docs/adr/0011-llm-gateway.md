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

Un seul secret Vault `llm-secrets` (`litellm-master-key`, `openrouter-api-key`),
même motif que les autres apps. Pas de Postgres/gestion de clés virtuelles côté
LiteLLM : une seule clé partagée suffit pour les deux consommateurs actuels
(usage perso, Sure plus tard) — à reconsidérer si ça ne suffit plus.

## Réseau et DNS

`llamacpp` (le backend d'inférence) restreint aux pods `litellm` par
`NetworkPolicy`, même motif que postgres/redis ailleurs. `litellm` (le point
d'entrée) sans restriction, comme les Services web des autres apps — accessible
depuis l'Ingress et depuis d'autres namespaces (Sure, plus tard) sans câblage
supplémentaire. Exposé sur `llm.tomlab.fr`.

## Première installation

1. Vault : `secret/llm-secrets` (`litellm-master-key`, `openrouter-api-key`) +
   policy `llm-policy` attachée au rôle partagé `external-secrets`
   (`platform/ai/externalsecret.yaml` a les commandes exactes).
2. DNS : `llm.tomlab.fr`.
3. Sync. Le premier démarrage de `llamacpp` télécharge le GGUF depuis Hugging Face
   (quelques minutes selon la bande passante) avant de répondre `Healthy`.
4. Vérifier `curl https://llm.tomlab.fr/v1/chat/completions` avec la clé LiteLLM,
   sur le modèle local puis sur un modèle `openrouter/*`.
