NIVEAU : N1 — correction du harnais, sans interface.
BRANCHE : feat/neuroforge-docs-pilot, copie isolée sous le worktree Documentation.
RÉFÉRENCE : 3482ba4e55fd75020f3cb666e49e81a5d4ecf8de
PÉRIMÈTRE : conversion URL file: en chemin natif dans tests/smoke.mjs.
MODIFICATION : import fileURLToPath et remplacement de URL.pathname ; assertions inchangées.
RÉFÉRENCE TEST : npm test reproduit le 404 avant correction, log conservé dans baseline/npm-test.json.
TESTS : 7 exécutions réussies, 4 pages HTTP contrôlées chacune ; trois répétitions dans le chemin attribué et quatre variantes de chemins.
CHEMINS : simple, espace, accent, combinaison # et % ; résultats dans tests/results.json.
VISUEL : N/A justifié — aucun octet des sources de l’application modifié.
DÉPENDANCES : fonction native Node, aucun paquet ajouté.
PRÉSERVATION : les 7 fichiers du lot documentaire précédemment indexés restent intacts ; seul le test est corrigé en plus du README documentaire préexistant.
RESTAURATION : original dans backup/smoke.mjs, diff minimal dans diffs/smoke.patch ; ne pas restaurer par-dessus des retouches ultérieures.
VERSION : version de l’application inchangée, aucun tag.
DÉPLOIEMENT : aucun.
VERDICT : VALIDÉ uniquement pour cette correction ; le pilote global conserve ses limites de couverture et ses instabilités shader.
