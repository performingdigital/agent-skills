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
- **Con staging:** il push su main pubblica l’immagine su GHCR. Il deploy in staging è facoltativo. Production parte manualmente e pubblica l’ultima build riuscita di main, non necessariamente la versione provata in staging. Se la policy richiede di promuovere soltanto versioni approvate, questa variante non basta.
- Se la politica non è chiara, chiedi quale flusso usare. Non creare ambienti fittizi. Configura GitHub Environments per gli ambienti effettivi, con branch ammessi, secret dedicati, storico e revisori dove supportati. Un trigger manuale non equivale a una seconda approvazione.

### Scegli i template

Leggi i file relativi a questa skill, non alla directory corrente. Sono esempi completi da adattare, non workflow da attivare senza verifica. Copia nella repository applicativa solo la variante scelta:

| Progetto | Sorgente | Destinazione |
|---|---|---|
| Senza staging | [production-direct.yml](templates/production-direct.yml) | `.github/workflows/production.yml` |
| Con staging | [staging.yml](templates/staging.yml) | `.github/workflows/staging.yml` |
| Con staging | [production.yml](templates/production.yml) | `.github/workflows/production.yml` |

Non abilitare insieme le due varianti di produzione. Mantieni la CI sulle PR separata dal rilascio. Il template manuale richiede una v3 che scriva il tag `:main` e restituisca `sha`, `digest` e `version` da publish. Verifica prima questi requisiti e completa la prima build su main prima di avviare Production.

### Migrare un progetto esistente

1. **Inventario.** Aggiorna i riferimenti remoti. Registra branch predefinito, SHA esclusivi, PR, workflow e trigger, versione e digest effettivi nei cluster, revisione Helm e percorso di ripristino. Se la copia locale è indietro, analizza i file remoti aggiornati. Non sovrascrivere lavoro locale.
2. **Compatibilità.** Confronta la action in uso e la v3. Per v1 controlla i prerequisiti Gateway API del chart e gli override prima di aggiornare. Verifica build, dotenvx, migrazioni retrocompatibili, immagine e versione runtime. Se sono necessari due build diverse per staging e produzione, risolvi prima questa dipendenza.
3. **Preparazione.** Scegli la variante, configura gli accessi sotto indicati, conserva i passi di build del progetto e rimuovi i trigger sostituiti nella stessa PR. Confronta `helm template` con i manifest correnti evitando di stampare Secret. Esegui `actionlint` sui file finali e i test del progetto. Non avviare un deploy reale per provare la sintassi.
4. **Transizione.** Concorda una finestra di rilascio. Verifica che il push o rename non possa avviare due pipeline. Consolida i branch secondo la sezione 2, tenendo un riferimento recuperabile agli SHA precedenti. Prima di attivare la produzione diretta, conferma che tutto il codice integrato sia rilasciabile.
5. **Primo ciclo.** Verifica in GHCR che `:main` e `:sha-<commit>` abbiano lo stesso digest. Con staging, verifica il primo rollout, l’assenza di una nuova release e i flussi applicativi. Prova il ripristino in staging. Senza staging pianifica la verifica immediata dopo il merge.
6. **Chiusura.** Dopo autorizzazione, verifica l'intero ciclo fino al pod (sezione 4). Conserva i riferimenti per il rollback. Solo dopo la verifica rimuovi risorse obsolete autorizzate e aggiorna le istruzioni del team. Riporta cosa è stato migrato, cosa resta manuale e quali verifiche mancano.

### Avviare un nuovo progetto

1. Crea o verifica `main` come default, protezioni, review, CODEOWNERS e CI. Non creare `develop` o `release`. Definisci se il merge autorizza il rilascio o richiede staging.
2. Prepara Dockerfile, .dockerignore, endpoint di salute, readiness probe, gestione versione e valori Helm per ogni ambiente reale. Verifica namespace, registry pull secret, accessi e compatibilità cluster. Non copiare le credenziali da altri progetti.
3. Controlla namespace e valori Helm, configura gli input e installa la variante selezionata tramite PR. Il primo deploy usa `helm upgrade --install`. Verifica il primo ciclo come ai punti 5–6.

### Configurazione dei template

- **Repository:** `APP_NAME` è il nome release Helm e immagine GHCR sotto `performingdigital`. I template presuppongono runner Ubuntu e Dockerfile autosufficiente; se necessario inserisci installazione dipendenze e build asset prima di build@v3. Escludi .git, secret e credenziali dal contesto.
- **Autorizzazioni:** verifica accesso alla composite action privata, push GHCR e permessi sui tag e sulle release. I template usano GITHUB_TOKEN con permessi per job. Se le policy richiedono un token dedicato, adatta anche il token del checkout di publish. Non fornire accesso al cluster ai job di build o publish.
- **GitHub Environments:** configura `KUBE_NAMESPACE` e i secret `KUBECONFIG` e `DOTENV_PRIVATE_KEY` per ciascun ambiente. La chiave serve per i file cifrati. Consenti solo main. In produzione manuale il via libera è il dispatch: eventuali reviewer sull'environment del deploy intervengono dopo publish. Se la policy richiede approvazione prima della pubblicazione, applicala prima di publish.
- **Solo con staging:** imposta `STAGING_AUTO_DEPLOY=true` per il deploy automatico. Se disattivato, i push compilano soltanto. Actions → Staging → Run workflow su main risolve il digest del tag GHCR già costruito per lo SHA corrente, senza ricompilare. Se manca, verifica il job di build. Limita la scrittura dei tag SHA ai workflow autorizzati.
- **GHCR:** limita la scrittura dell’immagine ai workflow autorizzati. `:main` è un riferimento mobile alla build, non alla produzione. Non usarlo come immagine nei manifest Helm. Non serve accesso Kubernetes per pubblicare la release.
- **Contratto immagine:** usa `ghcr.io/performingdigital/<app>:sha-<sha>@sha256:<digest>` e mantieni la label OCI `org.opencontainers.image.revision`. Verifica i workload sul cluster dopo il deploy: lo stato salvato da Helm non prova che i pod siano sani.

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
| `performingdigital/action-release/build@v3` | `name`, `token` | Tag `sha-<SHA>` e, sui push del commit di main, `main`; output `sha`, `digest` |
| `performingdigital/action-release/publish@v3` | `name`, `token`, `bump` opzionale; `sha` e `digest` insieme oppure entrambi omessi | Tag Git e GHCR, GitHub Release; output `sha`, `digest`, `version` |
| `performingdigital/action-release/deploy@v3` | `name`, `sha`, `digest`, `namespace`, `environment`, `kubeconfig`, `dotenvx-private-key` se necessario, `version` | Helm sul digest esistente, senza rebuild |

- **CI:** PR verso la base corretta. Test, analisi statica, lint e compilazione secondo il progetto. Riusa i workflow esistenti; separa i job quando cambiano permessi o responsabilità.
- **Build:** prepara dipendenze e asset prima della composite action. Evita credenziali nel contesto Docker, nei log e negli artifact. Verifica `.env.*`, `VITE_*` e config compilata: per promuovere tra ambienti servono asset indipendenti dall'ambiente. Il frontend di Financial usa `.env.production` in build: non replicare questa scelta per lo staging. I secret di environment non sono disponibili ai job esterni a quell'environment.
- **Deploy:** fai checkout dello SHA selezionato con `fetch-depth: 0` anche per `.deploy/values-<environment>.yaml`, override e dotenvx. Passa versione, SHA e digest come output di publish per la produzione manuale. Produzione diretta: passa SHA e digest espliciti da build a publish e deploy. Non usare tag mobili in Helm.
- **Concorrenza:** usa lo stesso blocco a livello di workflow per staging e produzione: `concurrency: {group: release, cancel-in-progress: false}`. Includi il rollback nello stesso gruppo. Il gruppo è locale alla repository. I workflow si aspettano in entrambe le direzioni, inclusa la build. Un nuovo run può sostituire quello in attesa; non contare su una coda FIFO. Dopo l’attesa conta l’ultima build riuscita quando parte il job, non quella al clic.
- **Promozione manuale:** `workflow_dispatch` senza input. Publish legge una sola volta `:main` da GHCR. Il digest è quello del manifest; lo SHA viene dalla label OCI. Se A è in staging e B è l’ultima build riuscita, viene pubblicata B, anche se il suo deploy di staging è stato saltato o è fallito. Se la build B è fallita prima del push, il tag indica ancora A. Se mancano tag o metadati, correggi la build: niente fallback a HEAD. Deploy usa esclusivamente gli output di publish, anche per il checkout.
- **Versione:** in staging ometti `version` (usa lo SHA); in produzione passa al deploy la versione restituita da publish. `bump` accetta `major`, `minor`, `patch` (default). Non presumere un incremento automatico da Conventional Commits. Il chart espone `APP_RELEASE_VERSION` al container app: verifica che il codice o l'entrypoint la consumi, ad esempio scrivendo `/app/version.txt` a runtime con permessi corretti.
- **Rollout:** verifica `--atomic`, `--wait`, `--wait-for-jobs`, timeout, readiness e compatibilità delle migrazioni. Helm non ripristina automaticamente il database. App, queue, scheduler, Reverb, worker e cronjob applicativi devono puntare allo stesso digest; i servizi esterni hanno immagini proprie.
- **Publish:** mai per staging. Solo alla decisione di andare in produzione, prima del deploy. Il tag Git, la GitHub Release e il tag GHCR identificano la stessa versione. Non dedurre la versione online dall’ultima release: verifica ambiente e cluster.
- **Retry:** separa build, publish e deploy in job con output SHA, digest e versione. Se publish fallisce, non distribuire. Se fallisce il deploy, ripeti solo quel job con gli stessi riferimenti (Re-run failed jobs), senza ricompilare o pubblicare nuovamente. Non sovrascrivere una produzione più recente.

### Operazioni quotidiane

- **Sviluppatore:** aggiorna main, crea un branch breve, prepara una PR rilasciabile con test, rischi e istruzioni di verifica. Dopo il merge segui la run corrispondente allo SHA, non semplicemente l'ultima.
- **Con staging:** verifica in GHCR quale immagine punta a `:main` e se è stata testata. Actions → Production → Run workflow → main → Run workflow. Il riferimento viene risolto quando parte Publish, non al clic. Controlla nel riepilogo versione, SHA e digest.
- **Se qualcosa fallisce:** build fallita → correggi il codice; staging fallito → indaga prima di autorizzare il rilascio, la build resta selezionabile; publish fallito → controlla il digest di `:main` prima del retry perché può essere cambiato; deploy fallito → ripeti solo il job fallito. Per tornare indietro usa la sezione 5.
- **Controlli di accettazione:** nessuna release in staging; produzione già allineata → nessun nuovo tag o rollout; staging assente → seleziona l’ultima build riuscita; digest non verificabile → stop; promozione → stesso digest, una versione; retry del deploy → nessuna nuova versione.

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

Per tag annotati confronta il commit dereferenziato `^{}` con lo SHA restituito da publish (nel dispatch lo SHA del run può essere diverso). Confronta il digest nel messaggio con quello GHCR e dei workload. Distingui digest dell’indice multiarch da quello della piattaforma del pod. Usa `exec` solo se autorizzato e se l’app usa quel file. Verifica pod pronti, restart recenti, eventi e, se disponibile, un health check applicativo. Non stampare secret o interi ambienti.

Riporta versione, SHA, esito e link del run, corrispondenza dei digest, anomalie e controlli non eseguiti. Se manca accesso al cluster non dichiarare verificata la produzione.

## 5. Rollback

Non presumere che esista `rollback.yml`. Verifica la release precedente, il digest disponibile, le migrazioni e la compatibilità della configurazione e dei Secret. Chiedi autorizzazione prima di modificare la produzione. Usa il workflow manuale approvato o la procedura Helm del progetto, nello stesso gruppo di concorrenza. Ridistribuisci l'artifact originale senza rebuild né nuovo tag; registra autore, ambiente, versione, SHA, digest ed esito. Ripeti i controlli sul cluster.
