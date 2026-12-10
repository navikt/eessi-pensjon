# EESSI Pensjon

Et meta-repo, med en samling med applikasjoner, bibliotek og verktøy - som utgjør EESSI Pensjon-systemet.

## Komme i gang

[meta fra npm](https://www.npmjs.com/package/meta) kloner repoene som er oppført i [`.meta`](.meta).
Hvert underrepo har sin egen Git-historikk.

### Installer verktøy

Du trenger Git, Node.js med npm og `meta`. På macOS kan du installere Git og Node.js
med [Homebrew](https://brew.sh/):

```sh
brew install git node
git --version
node --version
npm --version
```

På andre operativsystemer installerer du [Git](https://git-scm.com/downloads) og
[Node.js](https://nodejs.org/) med npm før du fortsetter.

Repoene i `.meta` bruker SSH-adresser. Før du installerer `meta` og kloner, må du ha
[satt opp en SSH-nøkkel i GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

Installer deretter `meta` globalt. Git-pluginen følger med:

```sh
npm install --global meta
```

Hvis terminalen ikke finner `meta`, sjekk at `bin`-mappen under `npm prefix -g`
ligger i `PATH`.

### Anbefalt Zsh-oppsett (valgfritt)

Bruker du Zsh, anbefaler vi [Oh My Zsh](https://ohmyz.sh/) for temaer og plugins
til terminalen. Følg [installasjonsveiledningen](https://github.com/ohmyzsh/ohmyzsh#basic-installation).
Oh My Zsh er ikke nødvendig for å bruke `meta`.

### Klon repoene

Bruk `meta git clone`, ikke bare `git clone`, for å hente både meta-repoet og underrepoene:

```sh
meta git clone git@github.com:navikt/eessi-pensjon.git
cd eessi-pensjon
meta git status
```

Har du allerede klonet meta-repoet med vanlig `git clone`, kjør dette fra rotmappen
for å hente manglende underrepoer:

```sh
make meta-update
```

Målet `meta-update` i [Makefile](Makefile) kjører `meta git update` og krever at `make`
er installert. Det kloner repoene i `.meta` som mangler lokalt, men oppdaterer ikke
repoer du allerede har klonet. Uten `make` kan du kjøre `meta git update` direkte.

Etter at nye repoer er lagt til i `.meta`, kjør `git pull` og deretter `make meta-update`.
Du kan fortsatt bruke Git som normalt i hvert underrepo.

Se [dokumentasjonen for npm-utgaven av meta](https://github.com/mateodelnorte/meta/blob/v2.2.25/README.md)
for flere kommandoer.

### Aktiver Git-hooks

Kjør dette fra rotmappen etter kloning:

```sh
make setup-githooks
```

Kommandoen aktiverer hooks i meta-repoet og underrepoer som har en `.githooks`-mappe.
Commit-meldingshooken i meta-repoet legger til `(epd)` på første linje hvis taggen mangler.
Kjør kommandoen på nytt etter at du har hentet nye underrepoer.

### Installer Java 25

På macOS kan du installere JDK 25 ([Eclipse Temurin](https://adoptium.net/))
med Homebrew:

```sh
brew install --cask temurin@25
```

Legg dette i `~/.zshrc` for å bruke Java 25 i nye Zsh-terminaler:

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 25)
export PATH="$JAVA_HOME/bin:$PATH"
```

Åpne en ny terminal og sjekk at begge kommandoene viser versjon 25:

```sh
java --version
javac --version
```

På Windows og Linux kan du følge [installasjonsveiledningen for Temurin](https://adoptium.net/installation/)
og velge JDK 25.

### Åpne i IntelliJ

Åpne `build.gradle` med `Open` (som prosjekt) i IntelliJ for å samle komponentene
i ett IntelliJ-oppsett. Se README-en i hvert underrepo for krav til bygging og lokal kjøring.

Velg JDK 25 som Project SDK og Gradle JVM for prosjekter som bruker Java 25.
Se byggoppsettet i hvert underrepo for prosjektets Java-krav.

## Dokumentasjon

### Architectural Decisions

Se [Architectural Decision Log](docs/adr/index.md) for prosjektet

### SonarQube

Les mer om bruk av [SonarQube](docs/dev/sonarqube.md)

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan rettes mot:

* Mariam (mariam.pervez at nav.no)

### For NAV-ansatte

Interne henvendelser kan sendes via Slack i kanalen #eessi-pensjon.

# For å hente ut info om siste ukes commits

```
script/changes.py
```
