---
name: developing-with-github
description: Gestisci branch, PR, migrazioni a main, GitHub Actions e rilasci Performing Digital con action-release v3, GHCR, Helm e Kubernetes. Usa per configurare CI/CD, pubblicare versioni, verificare deploy e pianificare rollback con o senza staging.
---

# GitHub e rilasci Performing Digital

Applica solo la sezione necessaria. Non trasformare una verifica in un deploy. Un push del branch di lavoro non autorizza il merge o la pubblicazione. Prima di un merge verifica quali ambienti attiva. Non aggirare protezioni o approvazioni.

## 1. Identifica il progetto e il flusso reale

```sh
git status -sb
git remote -v
gh repo view --json nameWithOwner,defaultBranchRef,mergeCommitAllowed,squashMergeAllowed,deleteBranchOnMerge
git ls-remote --symref origin HEAD 'refs/heads/main' 'refs/heads/develop' 'refs/heads/release'
gh pr list --state open --limit 100 --json number,baseRefName,headRefName
gh api 'repos/{owner}/{repo}/environments' --jq '.environments[].name'
```

Leggi le istruzioni locali, `.github/workflows/`, `.deploy/`, Dockerfile, `.dockerignore`, entrypoint e gestione della versione. Controlla trigger, ruleset, protezioni classiche, permessi, nomi dei secret e variabili, mai i valori. Un errore di accesso non dimostra l'assenza di configurazione. Non dedurre lo staging dal nome del progetto.

- **Produzione diretta:** se prevista, mantieni `push` su `main` → build → publish → deploy automatico. Non introdurre staging, approvazioni o trigger manuali senza richiesta. Financial è un esempio, non il default globale.
- **Con staging:** ogni merge genera una build. `STAGING_AUTO_DEPLOY=true` abilita il deploy automatico; altrimenti mantieni lo staging corrente e consenti la selezione manuale. Produzione manuale autorizzata: recupera e fissa automaticamente SHA e digest da staging all’avvio del job, mostra le PR incluse rispetto alla produzione, esegui publish una sola volta prima del deploy di produzione, poi promuovi lo stesso digest anche se lo staging cambia. Non ricompilare.
- Se la politica non è chiara, chiedi quale flusso usare. Non creare ambienti fittizi. Configura GitHub Environments per gli ambienti effettivi, con branch ammessi, secret dedicati, storico e revisori dove supportati. Un trigger manuale non equivale a una seconda approvazione.

## 2. Branch e pull request

Usa il branch di integrazione verificato, senza assumere `develop`. A migrazione completata `main` è l'unico branch permanente. Lavora su branch temporanei, evita push diretti, limita il commit ai file pertinenti. Per modifiche in un'altra repository con lavoro locale usa un worktree separato dalla base remota aggiornata.

Per le PR ordinarie: confronta con la base remota, esegui le verifiche pertinenti, attendi CI e review richieste, usa squash e rimuovi il branch temporaneo dopo il merge. Proteggi `main` e i workflow con ruleset e CODEOWNERS. Non considerare l'assenza di check una CI superata.

### Consolidamento di branch permanenti

1. Conferma il nome finale e quale branch deve conservare identità e regole. Aggiorna i riferimenti e registra gli SHA di partenza. Controlla PR aperte sia come base sia come head, commit esclusivi, tag, trigger, ambienti e riferimenti esterni.
2. Usa `git rev-list --left-right --count origin/develop...origin/main` e `git merge-tree --write-tree origin/develop origin/main` per anticipare divergenze e conflitti. Esamina anche `release` se presente. Non scartare modifiche non rilasciate.
3. Se occorre preservare entrambe le cronologie, usa una PR con merge commit, non squash. Verifica gli SHA originali con `git merge-base --is-ancestor` e confronta l'albero risultante con quello atteso. Fermati se le regole non consentono il merge necessario.
4. Se il default è `develop` e deve diventare `main`, dopo aver integrato il vecchio `main` sposta le PR aperte verso `develop`. Verifica che siano ancora aperte. Solo con autorizzazione, libera il nome `main` preservando un riferimento di recupero e verificando che il remoto non sia avanzato. Rinomina `develop` con l'API GitHub di rename, non ricrearlo con un push.
5. Ricontrolla default, PR, regole, workflow, ambienti e riferimenti locali (`git fetch origin --prune`, `git remote set-head origin -a`). Aggiorna istruzioni e automazioni che puntano ancora a `develop` se nel perimetro. Non eliminare branch locali con lavoro esclusivo.
6. **Ricontrolla i run dopo la rinomina:** può partire un altro deploy anche a parità di contenuto. Non riportare come corrente la prima release osservata.

## 3. Contratto di `performingdigital/action-release@v3`

La v3 è pubblicata. Prima di adottarla controlla il tag remoto e leggi i tre `action.yml` alla revisione effettiva: `v3` è mobile. Non sovrascrivere `v1` o `v2`. Se modifichi l'action condivisa, pubblicala prima di integrare i consumer. Verifica il run di release, la GitHub Release e il commit dei tag `v3` e `v3.x.y`.

| Action | Input principali | Risultato |
|---|---|---|
| `performingdigital/action-release/build@v3` | `name`, `token` | Push GHCR `sha-<SHA completo>`; output `sha`, `digest` |
| `performingdigital/action-release/publish@v3` | `name`, `sha`, `digest`, `token`, `bump` opzionale | Tag Git e Docker SemVer, GitHub Release e output `version` |
| `performingdigital/action-release/deploy@v3` | `name`, `sha`, `digest`, `namespace`, `environment`, `kubeconfig`, `dotenvx-private-key` se necessario, `version` | Helm sul digest esistente, senza rebuild |

- **CI:** PR verso la base corretta. Test, analisi statica, lint e compilazione secondo il progetto. Riusa i workflow esistenti; separa i job quando cambiano permessi o responsabilità.
- **Build:** prepara dipendenze e asset prima della composite action. Evita credenziali nel contesto Docker, nei log e negli artifact. Verifica `.env.*`, `VITE_*` e config compilata: per promuovere tra ambienti servono asset indipendenti dall'ambiente. Il frontend di Financial usa `.env.production` in build: non replicare questa scelta per lo staging. I secret di environment non sono disponibili ai job esterni a quell'environment.
- **Deploy:** passa SHA e digest come output della stessa build, mai da `latest`. Fai checkout dello SHA selezionato anche per `.deploy/values-<environment>.yaml`, override e dotenvx. Usa `fetch-depth: 0` per il versionamento e credenziali adeguate per Git e GHCR. Separa i permessi di build, cluster e pubblicazione ove possibile.
- **Concorrenza:** usa lo stesso blocco a livello di workflow per staging e produzione: `concurrency: {group: release, cancel-in-progress: false}`. Includi il rollback nello stesso gruppo. Il gruppo è locale alla repository. I workflow si aspettano in entrambe le direzioni, inclusa la build. Un nuovo run può sostituire quello in attesa; non contare su una coda FIFO. Dopo l’attesa conta la versione presente in staging quando parte il job, non quella al clic.
- **Promozione manuale:** usa `workflow_dispatch` senza input manuali. Nel primo job leggi da Kubernetes SHA e digest del rollout stabile in staging con accesso in sola lettura. Verifica generazione osservata, repliche aggiornate e disponibili, assenza di rollout in corso, provenienza dalla build riuscita. Se manca una verifica, interrompi senza attendere la build successiva. Non promuovere automaticamente HEAD. Se il digest è già attivo in produzione, termina senza pubblicare. Fissa SHA e digest come output e riusali per checkout, publish e deploy, anche se staging avanza. Se la versione è pubblicata ma il deploy è fallito, ripeti solo il deploy.
- **Versione:** in staging ometti `version` (usa lo SHA); in produzione passa al deploy la versione restituita da publish. `bump` accetta `major`, `minor`, `patch` (default). Non presumere un incremento automatico da Conventional Commits. Il chart espone `APP_RELEASE_VERSION` al container app: verifica che il codice o l'entrypoint la consumi, ad esempio scrivendo `/app/version.txt` a runtime con permessi corretti.
- **Rollout:** verifica `--atomic`, `--wait`, `--wait-for-jobs`, timeout, readiness e compatibilità delle migrazioni. Helm non ripristina automaticamente il database. App, queue, scheduler, Reverb, worker e cronjob applicativi devono puntare allo stesso digest; i servizi esterni hanno immagini proprie.
- **Publish:** mai per staging. Solo alla decisione di andare in produzione, prima del deploy. Il tag Git, la GitHub Release e il tag GHCR identificano la stessa versione. Non dedurre la versione online dall’ultima release: verifica ambiente e cluster.
- **Retry:** separa build, publish e deploy in job con output SHA, digest e versione. Se publish fallisce, non distribuire. Se fallisce il deploy, ripeti solo quel job con gli stessi riferimenti (Re-run failed jobs), senza ricompilare o pubblicare nuovamente. Non sovrascrivere una produzione più recente.

## 4. Verifica del rilascio

Distingui push, merge, CI, pubblicazione e stato reale del cluster. Per una verifica in sola lettura sostituisci i segnaposto con i riferimenti rilevati; non cambiare il contesto Kubernetes globale.

```sh
gh run list --workflow production.yml --limit 5 --json databaseId,headSha,status,conclusion,url
gh run view <run-id> --json headSha,conclusion,jobs
gh release view --json tagName,url,publishedAt
git ls-remote origin 'refs/tags/<versione>' 'refs/tags/<versione>^{}'
gh api 'repos/{owner}/{repo}/git/tags/<sha-oggetto-tag>' --jq '.message'
docker buildx imagetools inspect <immagine>:<versione>
kubectl config current-context
kubectl --context <contesto> -n <namespace> get deploy,sts,pods,cronjobs -o wide
kubectl --context <contesto> -n <namespace> rollout status deployment/<app> --timeout=60s
kubectl --context <contesto> -n <namespace> get events --field-selector type=Warning --sort-by=.lastTimestamp
kubectl --context <contesto> -n <namespace> exec deploy/<app> -- head -1 /app/version.txt
```

Per tag annotati confronta il commit dereferenziato `^{}` con lo SHA del run e il digest nel messaggio con quello GHCR e dei workload. Distingui digest dell'indice multiarch da quello della piattaforma del pod. Usa `exec` solo se autorizzato e se l'app usa quel file. Verifica pod pronti, restart recenti, eventi e, se disponibile, un health check applicativo. Non stampare secret o interi ambienti.

Riporta versione, SHA, esito e link del run, corrispondenza dei digest, anomalie e controlli non eseguiti. Se manca accesso al cluster non dichiarare verificata la produzione.

## 5. Rollback

Non presumere che esista `rollback.yml`. Verifica la release precedente, il digest disponibile, le migrazioni e la compatibilità della configurazione e dei Secret. Chiedi autorizzazione prima di modificare la produzione. Usa il workflow manuale approvato o la procedura Helm del progetto, nello stesso gruppo di concorrenza. Ridistribuisci l'artifact originale senza rebuild né nuovo tag; registra autore, ambiente, versione, SHA, digest ed esito. Ripeti i controlli sul cluster.
