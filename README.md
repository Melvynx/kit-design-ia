# Kit Design IA

Les skills gratuits du **Kit Design IA** : tu donnes à Claude 1 à 3 sites que tu aimes, il en tire ton propre style, puis il construit ta page avec. Ton site ne ressemble plus à tous les sites faits par l'IA.

## En 3 étapes

Tout se passe dans l'app [Claude](https://claude.ai/download), onglet **Code** (ou Claude Code, ou Codex).

### 1. Installe le kit (un seul prompt)

Ouvre n'importe quel dossier dans Claude et envoie cette phrase :

```text
Installe ces skills pour tous mes projets : https://github.com/Melvynx/kit-design-ia
```

Claude installe `/inspiration` et `/apple-design`. Ferme la session et ouvre-en une nouvelle pour qu'il les voie.

### 2. Crée ton style avec /inspiration

Tape `/inspiration` suivi de 1 à 3 sites que tu aimes, et dis ce qui te plaît dans chacun :

```text
/inspiration https://linear.app pour les couleurs, https://stripe.com pour la typo, https://www.kinfolk.com pour la mise en page
```

Claude ouvre chaque site sur ordi et sur mobile, prend des captures, relève les vraies couleurs, polices, tailles et arrondis, puis il mélange tout en un seul style à toi. Il te montre un aperçu et te demande si ça te plaît. Tu changes ce que tu veux, puis il l'enregistre.

Ton style est rangé dans ton cerveau, dans `inspiration/styles/<nom-du-style>.md` (ou dans `inspiration/` du dossier courant si tu n'as pas de cerveau).

### 3. Construis ta page avec ton style

Ouvre le dossier de ton site dans Claude, même dans une nouvelle session, et dis :

```text
Construis ma page avec le style <nom-du-style>
```

Claude relit ton style et le suit à la lettre : couleurs, polices, espacements, boutons. Puis il vérifie le résultat avec des captures sur ordi et sur mobile.

Pour peaufiner les animations et les détails façon Apple : `/apple-design`.

Tu as Node.js ? Tu peux aussi installer le kit avec cette commande :

```bash
npx skills add Melvynx/kit-design-ia -g -a claude-code -a codex -s '*' -y
```

## Les skills

| Skill | Ce qu'il fait | Comment l'utiliser |
| --- | --- | --- |
| [`inspiration`](skills/inspiration/SKILL.md) | Visite les sites que tu aimes (ordi et mobile), en relève les couleurs, polices et mises en page, et les mélange en un style à toi. Puis il construit ta page avec. | `/inspiration <liens>`, puis « Construis ma page avec le style <nom> » |
| [`apple-design`](skills/apple-design/SKILL.md) | L'approche d'Apple pour le web : mouvements fluides, ressorts, gestes, typo, retours visuels (d'[Emil Kowalski](https://github.com/emilkowalski/skills), licence MIT). | `/apple-design`, ou « audite mon interface avec apple-design » |

## Tu veux aller plus loin ?

Ce kit, c'est le cœur de ma méthode. Dans **AI Design PRO**, tu as les 12 skills (dont `/design-pro`, qui fait tout le process pour toi), 26 styles prêts à l'emploi et 15 leçons vidéo où je construis une vraie page de vente avec Claude.

Tout est expliqué ici : [codelynx.dev/design/vsl/watch](https://codelynx.dev/design/vsl/watch?utm_source=github&utm_campaign=design-kit-readme).

## Sécurité

Ces skills ne contiennent aucune clé ni donnée personnelle. `/inspiration` ne se connecte jamais à un site, ne remplit aucun formulaire et ne copie ni logo, ni photo, ni texte : il ne prend que le style.

## Licence

[MIT](LICENSE). Utilise, modifie et partage librement. `apple-design` garde sa propre licence MIT ([skills/apple-design/LICENSE](skills/apple-design/LICENSE)).

Fait par [Melvyn](https://codelynx.dev).
