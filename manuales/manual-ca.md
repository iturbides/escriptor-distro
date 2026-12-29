# Escriptor — Manual d'usuari

Versió del manual: 1 · desembre de 2026 · Idioma: català

Escriptor és un editor de text en Markdown minimalista per escriure sense distraccions. Funciona a Linux i macOS. Aquest manual descriu tot el que fa l'aplicació.

En un Mac, el símbol **⌘** és la tecla Command.

---

## Índex

1. [Què és Escriptor](#1-què-és-escriptor)
2. [Primers passos](#2-primers-passos)
3. [La finestra](#3-la-finestra)
4. [Documents i pestanyes](#4-documents-i-pestanyes)
5. [Desament i seguretat dels teus textos](#5-desament-i-seguretat-dels-teus-textos)
6. [Escriure en Markdown](#6-escriure-en-markdown)
7. [La barra lateral](#7-la-barra-lateral)
8. [Col·leccions](#8-colleccions)
9. [Etiquetes](#9-etiquetes)
10. [iTags: etiquetes intel·ligents](#10-itags-etiquetes-intelligents)
11. [Cercar als teus documents](#11-cercar-als-teus-documents)
12. [Canviar el nom dels fitxers](#12-canviar-el-nom-dels-fitxers)
13. [Corrector ortogràfic](#13-corrector-ortogràfic)
14. [Mode Revisió](#14-mode-revisió)
15. [Mode lectura](#15-mode-lectura)
16. [Aspecte: temes, zoom i pantalla completa](#16-aspecte-temes-zoom-i-pantalla-completa)
17. [Dreceres de teclat](#17-dreceres-de-teclat)
18. [Límits i coses que convé saber](#18-límits-i-coses-que-convé-saber)
19. [Resolució de problemes](#19-resolució-de-problemes)

---

## 1. Què és Escriptor

Escriptor desa els teus textos com a fitxers de Markdown normals (`.md`) al teu disc. No hi ha cap base de dades ni cap format propi: pots obrir-los amb qualsevol altre editor, copiar-los, sincronitzar-los amb el teu núvol o guardar-los en un control de versions.

Què el distingeix:

- **Col·leccions**: agrupen carpetes i fitxers sense moure'ls ni copiar-los. Un mateix fitxer pot estar en diverses col·leccions.
- **Etiquetes dins del text**: escrius `#narrativa` i ja està. No hi ha cap panell a part que mantenir.
- **iTags**: etiquetes amb superpoders. Marquen prioritats i porten el compte de paraules, amb objectius i una barra de progrés.
- **Mode Revisió**: et mostra una sola frase cada vegada perquè corregeixis amb calma.
- **Mode lectura**: el mateix document renderitzat, per llegir-lo còmodament.
- **Desament fiable**: desament automàtic amb protecció davant de conflictes i recuperació després d'un tancament inesperat.

## 2. Primers passos

### Instal·lar i obrir (Linux, AppImage)

1. Baixa el fitxer `Escriptor-….AppImage`.
2. Dona-li permís d'execució: clic dret › Propietats › Permisos › «Permet executar», o en un terminal `chmod +x Escriptor-*.AppImage`.
3. Fes-hi doble clic per obrir-lo.

Si no s'obre, mira la secció [Resolució de problemes](#19-resolució-de-problemes).

### Instal·lar i obrir (macOS)

1. Baixa el fitxer del teu Mac: `…-mac-arm64.dmg` (xip Apple, M1 o posterior) o `…-mac-x64.dmg` (Intel).
2. Fes doble clic al `.dmg` i arrossega **Escriptor** a la carpeta **Applications** (Aplicacions). Després expulsa el disc «Escriptor» i obre l’aplicació des d’Aplicacions.
3. La primera vegada macOS la bloqueja perquè no està certificada per Apple: obre-la, tanca l’avís i a **Configuració del Sistema › Privacitat i seguretat** prem **Obre igualment**.

### El manual dins de l'aplicació

La primera vegada que obres Escriptor s'obre aquest manual en una pestanya, en l'idioma de la interfície. És una **còpia sense desar**: hi pots escriure per provar i no es desa enlloc. Apareix a «Sense col·lecció» com qualsevol document obert sense col·lecció; en tancar la pestanya desapareix i no torna a obrir-se sola.

Per obrir-lo una altra vegada, **Ajuda › Manual d'usuari** (**F1**). Sempre s'obre la versió original. A **Ajuda › Manual de Markdown** hi ha una guia breu de la sintaxi de Markdown, a **Ajuda › Llicència d'ús** el text de les condicions d'ús i a **Ajuda › Llicències de tercers** els avisos del programari lliure i dels diccionaris que porta Escriptor (en anglès).

### Llicència i prova gratuïta

Escriptor es paga una sola vegada. Durant els **14 primers dies** funciona exactament igual que amb llicència: no hi ha avisos, marques ni límits. Passat aquest temps, sense llicència pots continuar **obrint, llegint i cercant** als teus documents, però no escriure, enganxar ni crear documents nous, i la barra d'estat mostra «Només lectura». Els teus fitxers no es toquen mai.

Per activar la teva llicència: **Ajuda › Introduir llicència…**, enganxa la clau que t'hem enviat (comença per `ESCR1-`) i prem **Activa**. No cal connexió a internet, ni ara ni després. A **Ajuda › Quant a Escriptor** veus el teu nom, la versió i fins a quina data inclou actualitzacions.

La llicència inclou **12 mesos d'actualitzacions** des de la compra. Qualsevol versió publicada en aquest temps, i la que ja tinguis instal·lada, funcionarà **sempre**; les versions posteriors necessiten renovar la llicència. Si instal·les una versió que la teva llicència no cobreix, Escriptor t'ho diu i es queda en només lectura fins que renovis o facis servir una versió anterior.

### El teu primer document

1. En obrir l'aplicació sense documents veuràs «Cap document obert». Prem **Nou** (Ctrl/⌘+N).
2. Escriu. El document es diu «Sense títol» i apareix amb la marca «Sense desar».
3. Desa'l amb **Ctrl/⌘+S**: s'obre el diàleg per triar carpeta i nom (proposa «Sense títol.md»).
4. A partir d'aquest moment el document es desa sol mentre escrius.

## 3. La finestra

De dalt a baix:

- **Barra de menús**: Fitxer, Edició, Visualització, Ajuda.
- **Pestanyes**: una per cada document obert.
- **Barra lateral** (esquerra): cercador, «Sense col·lecció», «Col·leccions» i «Etiquetes». Al seu peu, sempre a la vista: la **roda dentada** dels [ajustos](#ajustos) i les tres icones del **tema** (sistema, clar, fosc).
- **Editor** (centre): el teu text, en una columna de lectura còmoda.
- **Barra d'estat** (a baix), d'esquerra a dreta:
  - **Icona de la barra lateral**: amaga o mostra la barra lateral (en passar-hi el ratolí diu quina de les dues coses fa).
  - **Desat / Sense desar**: l'estat del document.
  - **Ull**: activa el Mode Revisió.
  - **Interruptor amb un llibre**: activa el [Mode lectura](#15-mode-lectura).
  - **Icona del teló**: [baixa el teló](#baixar-el-teló).
  - **Barra de progrés** (només si el document porta un objectiu `@words`): vegeu [iTags](#10-itags-etiquetes-intelligents).
  - **Recompte**: paraules, caràcters i minuts de lectura; **Ln/Col**: la posició del cursor.
  - **Idioma del corrector** (clic per canviar-lo).

## 4. Documents i pestanyes

### Crear, obrir i tancar

| Acció | Com |
|---|---|
| Document nou | Fitxer › Nou, o **Ctrl/⌘+N** |
| Obrir fitxers | Fitxer › Obre…, o **Ctrl/⌘+O**. Pots triar-ne diversos alhora |
| Desar | **Ctrl/⌘+S** |
| Anomena i desa… | **Ctrl/⌘+Maj+S** |
| Tancar la pestanya | **Ctrl/⌘+W**, la «×» de la pestanya o clic amb la roda del ratolí |
| Pestanya següent / anterior | **Ctrl+AvPàg (Mac: Ctrl+Fn+↓)** / **Ctrl+RePàg (Mac: Ctrl+Fn+↑)** |

Es poden obrir fitxers amb extensió `.md`, `.markdown`, `.mdown` i `.txt`.

En tancar una pestanya:

- Si és un fitxer ja desat, els canvis pendents **es desen sols** i la pestanya es tanca.
- Si és un document **nou sense desar** (o hi ha un conflicte, un error de desament, el fitxer ja no és al seu lloc o és només de lectura), Escriptor pregunta si vols **desar**, **no desar** o cancel·lar.

En tancar l'aplicació passa el mateix amb cada document. Si tries «No desis», l'esborrany també es descarta.

Escriptor obre **una sola finestra**: si obres un fitxer des del gestor de fitxers (o amb `Escriptor fitxer.md` en un terminal) mentre ja és obert, el fitxer s'afegeix a la finestra existent.

### Les pestanyes

- Una pestanya amb un **punt** en lloc de la «×» té canvis sense desar.
- Passa el ratolí per sobre d'una pestanya per veure'n la ruta completa.
- Quan tornes a obrir Escriptor, **tornen les pestanyes** que tenies i la que era activa. Els fitxers que ja no existeixen s'ometen sense avisar.
- Amb la barra lateral tancada, les pestanyes **s’esvaeixen en escriure** (a partir d’unes vuit lletres) i el text ocupa tot el full. **Tornen en moure el ratolí per la part de dalt** (la cinquena part superior) o en obrir la barra lateral, i es veuen un moment en canviar de document amb el teclat. Si hi ha un avís sobre el text, no s’amaguen. Es pot desactivar als [ajustos](#ajustos).

## 5. Desament i seguretat dels teus textos

### Desament automàtic

- Un document que ja és desat en un fitxer es **desa automàticament 2 segons després que deixis d'escriure** (i, com a màxim, cada 10 segons si escrius sense parar). També es desa en canviar de pestanya i en sortir de la finestra.
- Un document nou, sense fitxer, **no es desa automàticament**: fins que el desis amb Ctrl/⌘+S es conserva només com a esborrany.
- Les escriptures són **atòmiques**: s'escriu un fitxer temporal i se substitueix al final, perquè un tall de llum no deixi un fitxer a mitges.

### Esborranys i recuperació

Mentre escrius, Escriptor desa esborranys de seguretat dels documents oberts. Si l'aplicació es tanca de manera inesperada (un error, un tall de llum…), en tornar-la a obrir recupera els documents i t'avisa: «S'han recuperat N documents de la sessió anterior».

### Si el fitxer canvia fora d'Escriptor

Cada vegada que tornes a la finestra, Escriptor comprova si els fitxers oberts han canviat al disc. Si no tens canvis sense desar, **es tornen a carregar sols** amb la versió nova.

Si tenies canvis sense desar —o el fitxer canvia just mentre estàs escrivint—, apareix un avís sobre el text:

> Aquest fitxer ha canviat al disc mentre l'editaves. El desament automàtic està en pausa.

Tens dos botons:

- **Torna a carregar des del disc**: descarta els teus canvis no desats i carrega la versió del disc (et demana confirmació).
- **Conserva els meus canvis**: manté el que has escrit i, en desar, et pregunta si vols sobreescriure el que ha canviat fora.

Mai se sobreescriu un canvi extern sense que ho confirmis.

### Si el fitxer desapareix mentre el tens obert

Si esborres, mous o canvies de nom un fitxer obert des de **fora d'Escriptor** (o desconnectes el disc on és), en tornar a la finestra apareix un avís:

> Aquest fitxer ja no és al seu lloc (esborrat, mogut o reanomenat). El text continua aquí.

El desament automàtic s'atura: Escriptor **no torna a crear el fitxer pel seu compte**. El teu text continua a la pestanya i en un esborrany. Tu decideixes:

- **Torna a crear-lo** (o Ctrl/⌘+S): el desa una altra vegada on era. Útil si s'ha esborrat per error.
- **Anomena i desa…**: el desa on triïs.
- **Si l'has mogut i no has escrit res després**: tanca la pestanya, tria «No desis» i obre el fitxer des de la carpeta nova.
- **Si l'has mogut i has escrit alguna cosa després**: fes servir «Anomena i desa…», tria el fitxer a la carpeta nova i accepta reemplaçar-lo.

Si el fitxer torna al seu lloc, l'avís desapareix sol. Escriptor no sap on s'ha mogut un fitxer ni intenta endevinar-ho; si el reanomenes **des d'Escriptor**, la pestanya el segueix.

### Fitxers només de lectura

Escriptor **no modifica mai un fitxer només de lectura**. El pots obrir i llegir com qualsevol altre; si hi escrius, apareix un avís i els teus canvis es conserven en un esborrany. Amb **Anomena i desa…** (o Ctrl/⌘+S) els deses en un altre fitxer. Si li dones permís d'escriptura, en tornar a Escriptor es desa amb normalitat.

### Si no es pot desar

Si el desament falla (disc ple, permisos…), apareix un avís amb el motiu i el botó **Torna-ho a provar**. Els teus canvis continuen en pantalla i a l'esborrany.

### Com es desen els fitxers

- En desar un document nou o amb **Anomena i desa…**, s'afegeix `.md` si no escrius l'extensió, també si el nom porta un punt (`Capítol 1. El mar` es desa com a `Capítol 1. El mar.md`).
- Si amb **Anomena i desa…** tries un fitxer que és **obert en una altra pestanya**, aquella pestanya es tanca i queda només la que has desat. Si tenia canvis sense desar, no es desa res i Escriptor t'avisa perquè decideixis primer què fer-ne.
- Sempre en **UTF-8**. Si obres un fitxer que no és en UTF-8, Escriptor es nega a obrir-lo (per no fer-lo malbé) i t'ho diu.
- **Es respecta el format del fitxer**: si tenia marca BOM o salts de línia de Windows (CRLF), es mantenen en desar.
- Límit de mida: **20 MB** per fitxer.

## 6. Escriure en Markdown

Escriptor ressalta la sintaxi mentre escrius, sense amagar-la. Els símbols (`#`, `*`, `>`, `-`, els claudàtors dels enllaços…) es veuen en un to molt apagat, perquè destaqui el text:

| Escrius | Resultat |
|---|---|
| `# Títol`, `## Subtítol`, … | Encapçalaments de mida decreixent |
| `**negreta**` | Negreta |
| `*cursiva*` o `_cursiva_` | Cursiva |
| `~~ratllat~~` | Text ratllat |
| `` `codi` `` | Codi en línia |
| ```` ``` ```` en la seva pròpia línia | Bloc de codi (amb colors segons el llenguatge) |
| `> citació` | Citació |
| `- element` o `1. element` | Llistes |
| `[text](adreça)` | Enllaç |
| `---` | Línia separadora |

### Donar format sense saber la sintaxi

Escriptor **insereix** el marcatge al text (mai no l'amaga), de dues maneres:

- **Dreceres**: **Ctrl/⌘+B** negreta, **Ctrl/⌘+I** cursiva, **Ctrl/⌘+K** enllaç. Sense text seleccionat posen el parell de marques amb el cursor enmig. Amb l'enllaç, la destinació queda seleccionada perquè l'escriguis.
- **Barra de format**: apareix sobre el text seleccionat.
  - Amb el **teclat**: selecciona amb **Maj+fletxes**; la barra apareix després d'una petita pausa.
  - Amb el **ratolí**: selecciona mantenint premuda **Ctrl/⌘**. Una selecció normal amb el ratolí no la mostra; així no molesta en copiar o esborrar. (Maj+clic serveix per ampliar la selecció.)
  - Botons: **H1 H2 H3**, **negreta**, *cursiva*, enllaç, citació, llista i llista numerada. El botó «…» afegeix títols 4 a 6, ratllat, codi i llista de tasques.
  - Cada botó **alterna**: si el format ja està aplicat, el treu. Amb una selecció de diverses línies, les llistes, citacions i títols s'apliquen a totes (se salten les línies en blanc).
  - La barra es queda mentre encadenes formats; se'n va en escriure, en fer clic fora, amb **Escape** o en desplaçar el text. No apareix al Mode Revisió. Al tema fosc és fosca.

- La tecla **Tab** sagna; **Maj+Tab** treu el sagnat.
- Les línies llargues s'ajusten visualment a l'amplada de la finestra; no s'insereixen salts de línia.
- **Desfés**: Ctrl/⌘+Z · **Refés**: Ctrl+Y o Ctrl+Maj+Z (Mac: ⌘+Maj+Z). Cada document té el seu propi historial, que es conserva en canviar de pestanya.

## 7. La barra lateral

Té quatre zones:

1. **Cercador** (a dalt): vegeu [Cercar als teus documents](#11-cercar-als-teus-documents).
2. **Sense col·lecció**: els documents oberts que no pertanyen a cap col·lecció, inclosos els nous sense desar (en cursiva i de color) i els desats fora de les col·leccions. Sempre és visible.
3. **Col·leccions**: les teves col·leccions, amb les seves carpetes i fitxers.
4. **Etiquetes**: les etiquetes de tots els teus documents.

Cada zona es plega i es desplega prement-ne el títol.

- **Mostrar o amagar la barra lateral**: **Ctrl/⌘+\\** o **Ctrl/⌘+Maj+B** (o la icona de la barra lateral, a baix a l'esquerra de la barra d'estat). Ctrl/⌘+Maj+B funciona igual en qualsevol distribució de teclat.
- **Llengüeta**: quan la barra lateral és amagada queda a la vora esquerra una petita llengüeta amb punts, centrada en vertical. Un clic obre la barra i la llengüeta desapareix.
- **Finestres estretes**: si la finestra es fa tan petita que al text li quedarien menys d'uns 560 px (amb l'amplada per defecte, uns 820 px de finestra), la barra lateral **s'amaga sola** per deixar lloc a l'escriptura i **torna sola** en eixamplar la finestra. Si l'has tancada tu a mà, es queda tancada: obre-la amb la llengüeta, la icona de la barra d'estat o la drecera.
- En una finestra estreta la barra s'obre **damunt del text**, amb ombra, sense moure'l. Es tanca en obrir un altre document, en fer clic al text o amb **Escape** (no es tanca mentre fas servir el cercador, un camp de canviar el nom o un menú). Si eixamples la finestra amb la barra oberta, queda com a barra normal.
- **Canviar-ne l'amplada**: arrossega la vora dreta (entre 200 i 480 píxels). Amb la vora enfocada, també amb les fletxes esquerra i dreta. L'amplada es recorda.
- A la barra lateral, els fitxers que ja són oberts en una pestanya es mostren en **negreta**.

## 8. Col·leccions

Una **col·lecció** és una llista de carpetes i fitxers del teu disc. **No mou ni copia res**: és només una manera d'agrupar-los. Un mateix fitxer pot estar en diverses col·leccions. Les col·leccions es desen al teu ordinador (no se sincronitzen entre equips).

### Crear una col·lecció

Prem el **«+»** al costat de «Col·leccions», escriu el nom i prem Intro.

### Afegir contingut

Clic dret sobre la col·lecció:

- **Afegeix fitxers…**: tria un o diversos fitxers.
- **Afegeix una carpeta…**: afegeix una carpeta sencera. Se'n mostren les subcarpetes com un arbre i tots els fitxers de text que conté. Si després apareixen fitxers nous a la carpeta, es veuen a la col·lecció.
- **Afegeix el document actual**: afegeix el fitxer de la pestanya activa (només si és desat).
- **Canvia el nom**: canvia el nom de la col·lecció (només de la col·lecció, no de cap carpeta).
- **Elimina la col·lecció**: esborra **només la llista**; els teus fitxers i carpetes no es toquen. Demana confirmació.

### Treballar amb els fitxers d'una col·lecció

- **Clic** en un fitxer: l'obre (o l'activa si ja era obert).
- **Clic dret** sobre un fitxer: **Obre**, **Canvia el nom** i **Treu de la col·lecció** (per a un fitxer que arriba a través d'una carpeta, l'opció és **Treu la carpeta «X» de la col·lecció**).
- Si un fitxer o carpeta de la col·lecció ja no existeix al disc, es mostra amb la marca **«no trobat»**; el pots treure de la col·lecció.
- Amb les carpetes plegades, la **icona d'una carpeta es pinta d'un verd suau** si té un document obert en una pestanya; d'un verd encara més suau si aquest document és en una subcarpeta plegada. Així saps on és cada document encara que tanquis les carpetes.
- Una col·lecció mostra com a màxim els **2000 primers fitxers**; si n'hi ha més, ho indica.

## 9. Etiquetes

Una **etiqueta** és una paraula precedida de `#` dins del teu text: `#narrativa`, `#idees`, `#Cafè`. Es veuen en color violeta i apareixen al panell **Etiquetes** de la barra lateral. No cal crear-les enlloc.

### Què es considera una etiqueta

- Comença amb `#` al principi de línia o després d'un espai, i li segueix una **lletra**: `#narrativa` sí; `# Títol` (un encapçalament), `#123` i `a#b` no.
- Pot contenir lletres (amb accents, ç i ñ), números, `_`, `-` i el punt volat (`#novel·la`); no pot acabar en `-` ni en `·`.
- **No distingeix majúscules**: `#Narrativa` i `#narrativa` són la mateixa.
- **No compten** les que són dins de blocs de codi, de codi en línia o del bloc de metadades del principi del fitxer (entre línies `---`).
- Una etiqueta pot portar un sufix amb `@` (vegeu [iTags](#10-itags-etiquetes-intelligents)): `#narrativa@1` és l'etiqueta «narrativa».

### El panell d'etiquetes

- Cada etiqueta porta al costat el **nombre de documents** que la fan servir. Es mostren en gris per no distreure; en passar el ratolí es ressalten en violeta. Les que tenen prioritat van emmarcades amb el seu color.
- Ordre: primer les que tenen prioritat (1, 2, 3); després les més usades; a igualtat, alfabètic.
- **Clic** en una etiqueta: llista a sota els documents que la porten (oberts i de les col·leccions). Clic en un per obrir-lo. Clic una altra vegada a l'etiqueta per tancar la llista.
- Per defecte les etiquetes són **globals**: es veuen totes, siguis a la col·lecció que siguis. Sota el títol del panell, una línia diu què s’està mostrant. Amb l’**interruptor** de la capçalera «Etiquetes» (a la dreta del títol) pots alternar entre veure totes les etiquetes i veure només les de les col·leccions actives i les prioritats; l’estat es recorda entre sessions. Desactivat, només es veuen les etiquetes de les **col·leccions actives** (les que tenen algun document obert) i les que porten prioritat (`@1` a `@3`), que es veuen sempre. Els números continuen comptant tots els documents, i en prémer una etiqueta surten **sempre tots** els documents que la porten, de qualsevol col·lecció.
- Les etiquetes d'un document obert s'actualitzen mig segon després de deixar d'escriure, sense necessitat de desar.

## 10. iTags: etiquetes intel·ligents

Una **iTag** és una etiqueta amb un sufix: `#etiqueta@funció`. L'`@` va enganxada a l'etiqueta, sense espais. El fitxer continua sent text pla: en un altre editor es veu com a text normal. Regla general: **un sufix per aparició** de l'etiqueta. El sufix no distingeix majúscules.

### 10.1 Prioritats: `@1`, `@2`, `@3`

Marquen la importància d'un document dins d'una etiqueta: **1** alta, **2** mitjana, **3** baixa.

```
Capítol urgent #narrativa@1
Capítol per més endavant #narrativa@3
```

- La prioritat és **del document** (d'aquella aparició). Un capítol pot ser `#narrativa@1` i un altre `#narrativa`.
- Al panell d'etiquetes apareix una **insígnia rodona amb el número**, de color corall (1), ambre (2) o blau grisós (3). El número fa que no depengui només del color.
- Les etiquetes amb prioritat es col·loquen **primer**. La prioritat d'una etiqueta és la millor de les seves aparicions.
- En obrir una etiqueta, els seus documents s'ordenen per prioritat (1, 2, 3) i els que no la declaren van al final.
- Si una etiqueta apareix diverses vegades en un document amb prioritats diferents, val la més alta.

### 10.2 Objectius de paraules: `@words`

Serveix per fixar quantes paraules ha de tenir un document i veure'n l'avenç en una **barra de progrés** a la barra d'estat.

| Escrius | Significa | Es considera complert |
|---|---|---|
| `#article@words/600` | **Objectiu**: arribar a 600 paraules | De 600 a 630 (marge del 5 % per sobre) |
| `#article@words/2000+` | **Mínim**: almenys 2000, sense sostre | Des de 2000 |
| `#resum@words/300-` | **Límit**: com a màxim 300 | Des del principi fins a 300 |
| `#nota@words/550-650` | **Rang**: entre 550 i 650 | De 550 a 650 |

El número és lliure (100, 600, 5000…). S'escriu sense punts de milers.

**La barra de progrés**

- Apareix a la barra d'estat, **just on acaba la barra lateral**, amb el nom de l'etiqueta a l'extrem esquerre i el **percentatge completat** a dins.
- **Grisa** mentre no arribes a l'objectiu (encara que siguis al 99 %); **verda** en complir-lo.
- Si te n'excedeixes, la barra verda es queda al 100 % i l'**excés** creix a la dreta, en gris, amb el text «**N paraules de més**».
- Amb un **límit** (`/300-`), la barra és verda des del principi (estar per sota del límit és el correcte) i només l'excés és gris.
- Passa el ratolí per sobre per veure'n el detall (etiqueta, paraules, objectiu). **Clic** a la barra obre aquesta etiqueta al panell lateral.
- Si la finestra és estreta, la barra s'encongeix i s'oculten abans el temps de lectura i els caràcters.
- El document actiu es compta a l'instant, sense desar.

**Regles**

- En cada document **només compta la primera** iTag `@words`, llegint de dalt a baix. Les altres s'ignoren i a l'editor es veuen **en gris apagat**; en passar-hi el ratolí per sobre, un avís ho explica.
- Un objectiu que no s'entén (`@words/0`, `@words/abc`, `@words/650-550`…) no dona barra i no produeix cap error.
- Les paraules es compten igual que a la barra d'estat.

### 10.3 Sumar diversos fitxers: el total de l'etiqueta

Si escrius una novel·la per capítols, pots fixar **un sol objectiu per a tots**. La regla és **apuntar-s'hi**: només sumen els fitxers que porten `@words` amb l'etiqueta.

Exemple (els tres fitxers són a la mateixa col·lecció):

- Capítol 1: `#narrativa@words/80000` — declara l'objectiu i suma.
- Capítol 2: `#narrativa@words` — s'uneix a la suma i fa servir l'objectiu del capítol 1.
- Capítol 3: `#narrativa` — **no** suma, perquè no porta `@words`.

Resultat: als capítols 1 i 2, la barra mostra el percentatge de **la suma d'ambdós** respecte a 80 000 paraules. El capítol 3 no compta, per molt que escriguis.

Regles del total:

- Se sumen els fitxers de **la mateixa col·lecció**. Un document que no pertany a cap col·lecció compta només per ell mateix.
- Si un fitxer és a diverses col·leccions, es fa servir la primera que el conté.
- Si dos fitxers declaren xifres diferents per a la mateixa etiqueta, guanya la del document que tens obert; si aquest no porta xifra, la del primer per ordre de nom.
- Un fitxer participa només en l'etiqueta de la seva primera `@words`.

**El desglossament al panell d'etiquetes.** En prémer una etiqueta, els documents que sumen mostren a la dreta **les seves paraules**, i a sota apareix el **Total** (o **Total a «col·lecció»**, si l'etiqueta suma en diverses col·leccions, amb una línia per col·lecció). Els documents de l'etiqueta que no porten `@words` apareixen a la llista sense xifra i no entren al total.

## 11. Cercar als teus documents

Prem **Ctrl/⌘+Maj+F** (o Edició › Cerca als documents) per portar el cursor al camp de cerca de la barra lateral. Si la barra era amagada, es mostra.

- Mentre hi ha text al camp, els **resultats substitueixen** les seccions de la barra lateral; en esborrar-lo o prémer **Escape** tornen.
- Dos grups: **Per nom** i **Al contingut**, cadascun amb el seu nombre de resultats. Cada resultat mostra el nom del fitxer, la col·lecció a la qual pertany i, si coincideix el contingut, un fragment amb la coincidència ressaltada.
- Sota el camp s'indica quants fitxers coincideixen.
- **Intro** obre el resultat seleccionat; **↑ ↓** mouen la selecció; també es pot fer clic. En obrir un resultat de contingut, l'editor **salta a la primera coincidència i la ressalta** fins que moguis el cursor o editis.
- **No distingeix accents ni majúscules** (`capitol` troba «Capítol»), però **la ñ i la ç són lletres diferents** (`canco` no troba «cançó»).
- Calen **almenys 2 lletres**.
- Una cerca de diverses paraules es pren com a **frase literal** (les paraules han d'aparèixer seguides).
- Cerca als fitxers de les col·leccions i als **documents oberts amb el seu text actual**, encara que no siguin desats (aquests surten com a «Sense col·lecció»).
- Es mostren com a màxim **300 resultats**.

### Cerca i reemplaça dins del document

Amb **Ctrl/⌘+F** (Edició › Cerca al document…) apareix un panell flotant a dalt a la dreta del text; amb **Ctrl+H (Mac: Opció+⌘+F)** (Edició › Reemplaça al document…) apareix amb el camp de reemplaçar. Si tenies text seleccionat, ja hi surt escrit al camp.

- Totes les coincidències es ressalten i el comptador mostra «2 de 3». **Retorn** va a la següent i **Maj+Retorn** a l'anterior; **Esc** tanca el panell i deixa el cursor al text.
- Tres interruptors: **Aa** distingeix majúscules i minúscules (desactivat per defecte), **ab** paraula sencera i **.\*** expressió regular. Els accents sempre compten: «solo» no troba «sólo».
- **Reemplaça** canvia la coincidència seleccionada i passa a la següent; **Tot** les canvia totes d'un cop, i un sol **Ctrl/⌘+Z** ho desfà. En acabar, el panell indica quantes s'han reemplaçat («S'han reemplaçat 3 coincidències»). Amb una expressió regular pots fer servir `$1`, `$2`… al text de reemplaçament.
- Només actua al document obert. Per cercar a tots els documents fes servir el cercador de la barra lateral (**Ctrl/⌘+Maj+F**); no hi ha reemplaçament massiu entre fitxers.

## 12. Canviar el nom dels fitxers

Pots canviar el nom d'un fitxer desat de diverses maneres:

- **Doble clic** a la seva pestanya.
- **F2** o Fitxer › Canvia el nom… (sobre el document actiu).
- Clic dret › **Canvia el nom** en un fitxer d'una col·lecció o de «Sense col·lecció».

En canviar el nom:

- Només s'edita el **nom**; l'**extensió** es conserva.
- **Mai no sobreescriu** un altre fitxer: si ja n'hi ha un amb aquest nom, t'avisa.
- Un nom no pot ser buit, ni contenir `/ \ : * ? " < > |`, ni acabar en punt; tampoc no són vàlids els noms reservats de Windows (`CON`, `NUL`…) ni els de més de 255 bytes.
- Si tens canvis pendents, es desen abans de canviar el nom. Si hi ha un conflicte amb el fitxer al disc (vegeu la secció 5), et demana resoldre'l primer.
- Les **col·leccions, la sessió i els esborranys** s'actualitzen sols perquè continuïn apuntant al fitxer.
- Un document **sense desar** no se'n pot canviar el nom: se li posa en desar-lo.
- **Escape** cancel·la.

## 13. Corrector ortogràfic

- Subratlla les paraules mal escrites mentre escrius.
- Idiomes disponibles: **castellà**, **anglès**, **català** i **francès**. Per defecte, el corrector fa servir l'idioma de la interfície. Es tria a la barra d'estat (clic al nom de l'idioma), per document, i Escriptor ho recorda per a cada fitxer. «Sense corrector» el desactiva.
- **Altres idiomes (alemany, italià, portuguès…): instal·lar un diccionari.** Al selector d'idioma del corrector, tria **Instal·la un diccionari…** i selecciona un fitxer `.dic` (l'`.aff` amb el mateix nom ha de ser a la mateixa carpeta; també pots triar els dos alhora). Escriptor el valida, el copia a la seva carpeta de dades i el deixa disponible al selector amb el nom de l'idioma. Per treure'l, tria **Treu «…»** al mateix menú (el fitxer original no es toca).
  - Serveixen els diccionaris **Hunspell** de LibreOffice i projectes similars (per exemple, els del repositori `wooorm/dictionaries` o els de les extensions de LibreOffice, descomprimint l'`.oxt`). L'`.aff` ha de declarar `SET UTF-8`.
  - Cada diccionari té la seva pròpia **llicència**, que és responsabilitat de qui l'instal·la; Escriptor no n'inclou cap a part dels de castellà, anglès, català i francès.
  - Per ara cal descomprimir a mà els `.zip` i `.oxt` i triar el `.dic` i l'`.aff`.
- **Clic dret** sobre una paraula subratllada: suggeriments de correcció, **Afegeix al diccionari** (perquè no es torni a marcar) i **Ignora**.

## 14. Mode Revisió

Pensat per **corregir** un text, no per escriure. Atenua tot menys **la frase** on és el cursor, i el cursor es torna **vermell** per recordar-te que estàs revisant. El text no canvia.

**Activar-lo**: la icona de l'**ull** a la barra d'estat, **Ctrl/⌘+Maj+E** o Visualització › Mode Revisió. No es recorda en tornar a obrir l'aplicació.

- Tot el text va atenuat menys la frase que toca el cursor; si el cursor no és en cap, tot queda atenuat. El text **seleccionat** no s'atenua.
- El corrector ortogràfic continua actiu.

**Què és una frase** (per al Mode Revisió)

- Un **salt de línia real** (Intro) acaba sempre una frase; l'ajust visual de línia no compta.
- Un **punt** acaba la frase, tret que el que segueix sigui un caràcter que no és un espai (com a `3.5`).
- Una **coma mai** no acaba la frase: així, una coma posada per error en lloc d'un punt es nota de seguida.
- Després de `…`, `...`, `?`, `!` i d'un punt dins de cometes, es mira el que segueix (saltant espais i signes d'obertura com `¿ ¡ « " “ ( —`): si és **minúscula**, la frase continua; si és **majúscula**, número o final de text, s'acaba.
- Les **abreviatures** més comunes en castellà, català i anglès (`Sr.`, `Sra.`, `Dr.`, `Dra.`, `Prof.`, `Mr.`, `Mrs.`, `Ms.`, `Ph.D.`, `e.g.`, `i.e.`, `p. ex.`, `pàg.`, `núm.`, `Fig.`…) no acaben la frase quan el que segueix comença per majúscula (`Sr. Pere`). Amb minúscula després, el punt sí que l'acaba.
- No es tracten com a abreviatures `etc.`, `a. m.`, `Inc.`, `Ltd.`, `no.` ni `est.`, perquè solen tancar frase o són paraules normals. Tampoc no es reconeixen encara les inicials soltes (`J. R. R. Tolkien`).

## 15. Mode lectura

Per **llegir** un document (el manual, un capítol ja acabat, les teves notes) amb el Markdown ja renderitzat: títols, negretes, llistes, taules, citacions i enllaços tal com quedaran, sense els signes `#`, `**`, etc.

**Activar-lo i desactivar-lo**: l'**interruptor amb el llibre** de la barra d'estat (just després de l'ull), **Ctrl/⌘+Maj+L** o Visualització › Mode lectura. És la mateixa finestra: el text es transforma amb un fos suau i, en tornar-lo a prémer, tornes a l'editor. **Escape** també en surt.

- Funciona en pantalla completa amb la drecera (si la barra d'estat no es veu, no hi ha interruptor, però **Ctrl/⌘+Maj+L** continua valent).
- **Cada document guarda el seu estat** mentre és obert. En tancar l'aplicació o el document no es recorda: sempre arrenquen en mode edició.
- En entrar, la lectura et porta on era el teu cursor; en sortir, l'editor torna on anaves llegint (sense moure el cursor).
- L'**ull** (Mode Revisió) queda atenuat i sense efecte mentre llegeixes; en tornar a editar, tot continua com estava.
- Una cerca de contingut que salta a una coincidència et treu de la lectura d'aquest document, per portar-te al text.

**Què es veu**
- Títols, èmfasi, ratllat, llistes, caselles de tasques (`- [ ]`, `- [x]`, només de lectura), citacions, taules, línies horitzontals i codi (en gris, sense colors de sintaxi).
- Les **etiquetes** (`#narrativa`, `#narrativa@words/600`) es veuen en violeta, com a l'editor. El bloc de metadades del principi (`---` … `---`) no es mostra.
- **Capçalera de dades o separador d'escena?** Si el fitxer comença amb `---`, el que hi ha fins al següent `---` es tracta com a metadades només si **totes** les línies ho semblen (`títol: La casa`, llistes, comentaris o línies amb sagnat), com a les capçaleres d'Obsidian, Hugo, Jekyll o Astro. Si hi ha una sola línia de text normal, és un separador i es mostra tot. Si alguna vegada una escena es prengués per dades (per exemple, un diàleg de teatre en què cada línia és `Joan: Hola`), deixa una línia en blanc després del primer `---`. A l'editor sempre es veu tot, i el teu fitxer no canvia en cap cas.
- Els **enllaços** `http`, `https` i `mailto` s'obren al teu navegador o programa de correu; els enllaços a un títol (`#seccio`, com a l'índex d'aquest manual) et desplacen fins a ell. Qualsevol altre enllaç s'ignora.
- Les **imatges no es carreguen**: en lloc seu apareix el text alternatiu.
- Els **salts de línia** surten tal com els escrius: un Intro és un salt de línia i les línies en blanc de més es conserven (la distància que deixes és la que veus). Amb l'ajust «Respectar els salts de línia» desactivat, se segueix el Markdown estàndard: un sol Intro uneix les línies i només una línia en blanc separa paràgrafs.
- L'HTML escrit dins del text no s'interpreta: es mostra com a text.
- La lectura fa servir la mateixa tipografia i la mateixa amplada de columna que l'editor.

### Marcar text

Com subratllar en paper: selecciona una frase, fes clic dret i tria **Marca ›**; apareixen cinc cercles de colors (groc, verd, blau, rosa i violeta). Serveix per tenir a la vista allò que deixes pendent mentre treballes.

- Per **treure** una marca o canviar-ne el color, fes clic dret sobre el text marcat: apareix **Treu la marca**, i **Marca ›** serveix per triar un altre color. També pots seleccionar un tros de text i marcar-lo o treure-li la marca.
- Les marques són **només visuals**: no s'escriuen al teu fitxer, no el donen per modificat i no surten en imprimir, exportar ni en el mode lectura. Qualsevol programa obre el teu `.md` exactament igual que sempre.
- Es guarden dins d'Escriptor, **en aquest ordinador**, lligades al document. Hi continuen en tancar i tornar a obrir (també en un document nou sense desar, i si el deses o el reanomenes des d'Escriptor). Amb **Anomena i desa…**, la còpia porta les mateixes marques i l'original conserva les seves. **No viatgen amb el fitxer**: si copies el `.md` a un altre ordinador, allà no hi seran.
- Es mouen amb el text mentre escrius. Si escrius dins d'una marca, s'eixampla; si escrius just al principi o al final, no. Si esborres tot el text marcat, la marca desapareix amb ell. Amb Ctrl/⌘+Z pots desfer una marca o recuperar-la.
- Si edites el fitxer amb **un altre programa**, en obrir-lo una marca només es mostra si la seva frase continua exactament igual; si ha canviat, aquesta marca es descarta.
- Treure una marca l'esborra del tot: no en queda cap historial. Si la necessites un altre cop, torna a posar-la.

### Exportar i imprimir

Des d'**Fitxer › Exporta › Com a PDF…**, **Com a HTML…** o **Com a Word (.docx)…** (i **Fitxer › Imprimeix…**, Ctrl/⌘+P) pots treure el teu text d'Escriptor per enviar-lo, imprimir-lo o publicar-lo. Funciona igual des de l'editor que des del mode lectura, amb documents desats o nous, i no modifica el teu fitxer.

- El resultat es genera a partir del text, no del que veus en pantalla: sempre surt **clar, sobre fons blanc**, amb tipografia de lectura, marges còmodes i mida A4 al PDF. L'HTML és un únic fitxer que s'obre en qualsevol navegador.
- El nom proposat és el del document (`Informe.pdf`) i la carpeta, la del document (o Documents, si encara no l'has desat). No cal que escriguis l'extensió: s'afegeix sola. Si ja existeix un fitxer amb aquest nom, se't pregunta abans de reemplaçar-lo.
- El bloc de metadades del principi (`---` … `---`) no s'hi inclou.
- El **Word (.docx)** fa servir els estils de Word de debò (Títol 1…6, Normal, Cita, Codi), llistes amb pics i numeració pròpies, taules i les imatges incloses, de manera que pots continuar editant-lo i canviar-ne l'aspecte des de Word o LibreOffice. Va en A4, amb tipografia Calibri. Les imatges que Word no admet (SVG, WebP) surten amb el seu text alternatiu.
- Les **imatges** que són al teu ordinador (`![Far](img/far.png)`, ruta relativa a la carpeta del document) s'inclouen dins del fitxer. Les imatges d'internet no es descarreguen: apareix el seu text alternatiu.
- **Etiquetes**: les línies formades només per etiquetes (`#novella #idees`) no surten, i de les iTags se'n treu la part `@…` (`#novella@words/600` surt com `#novella`). Una etiqueta escrita dins d'una frase es queda com a text normal, i el codi (en línia o en blocs) no es toca mai.
- Els **salts de línia** es tracten igual que en el mode lectura (vegeu l'ajust «Respectar els salts de línia»). Al Word, cada Intro és un paràgraf i cada línia en blanc de més, un paràgraf buit.

## 16. Aspecte: temes, zoom i pantalla completa

- **Tema**: clar, fosc o el del **sistema** (per defecte). Es tria amb les tres icones del peu de la barra lateral, al costat de la roda dentada (o Visualització › Canvia el tema, que funciona també amb la barra amagada). Es recorda.
- **Zoom**: Visualització › Amplia / Redueix / Mida real (Ctrl/⌘++, Ctrl/⌘+−, Ctrl/⌘+0). Ampliar funciona amb la tecla «+» tal com la produeix el teu teclat: en un teclat espanyol o català n'hi ha prou amb Ctrl/⌘++ (sense Maj); en un d'americà, Ctrl/⌘+= o Ctrl/⌘+Maj+=. També serveix el «+» del teclat numèric.
- **Pantalla completa**: **F11** o Visualització › Pantalla completa (Mac: **Ctrl+⌘+F** o Visualització › Pantalla completa).
- **Idioma de la interfície**: castellà, anglès, català o francès. Per defecte segueix el del sistema operatiu; es canvia a **Visualització › Idioma de la interfície** i s'aplica la propera vegada que obris Escriptor (no es recarrega al moment per no arriscar el que estiguis escrivint).

### Ajustos

Obre els ajustos amb la **roda dentada** al peu de la barra lateral (només visible amb la barra oberta), amb **Visualització › Ajustos…** o amb **Ctrl/⌘+,**. Es tanquen amb **Esc** o amb la ✕. Els canvis s’apliquen a l’instant i no hi ha botó de desar.

- **Desament automàtic**: activat per defecte. Si el desactives, els documents només es desen quan tu ho ordenes (Ctrl/⌘+S); en tancar una pestanya amb canvis, Escriptor et pregunta. Els esborranys continuen protegint el teu text davant d’un tancament inesperat. En tornar-lo a activar es desen els canvis pendents.
- **Restaura les pestanyes en obrir**: activat per defecte. Desactivat, Escriptor arrenca sense pestanyes (la recuperació després d’un tancament inesperat funciona sempre).
- **Ocultació automàtica de barres laterals**: desactivat per defecte. En activar-lo, la barra lateral i aquest panell d'ajustos s'amaguen sols perquè mai no t'ocupin lloc en escriure. La barra lateral flota **damunt** del text quan l'obres (sense moure'l). Tot el que és obert s'amaga: en **teclejar** o **fer clic** al text (encara que l'hagis obert a propòsit), o als 3, 5 o 10 segons (a tria teva) amb el punter fora de les barres. Mentre el punter és sobre una barra, es queda oberta; tampoc no s'amaga mentre uses el cercador, un camp de nom o un menú. La barra lateral s'obre acostant el punter a la **vora esquerra**, amb la llengüeta, la icona o Ctrl/⌘+Maj+B (el panell, amb la roda dentada o Ctrl/⌘+,). Si tanques la barra a mà, la vora no la torna a obrir fins que l'obris una altra vegada.
- **Amaga les pestanyes en escriure**: activat per defecte. Amb la barra lateral tancada, les pestanyes s’esvaeixen mentre escrius ([més detalls](#les-pestanyes)). Desactivat, són sempre a la vista.
- **Interlineat**: quatre opcions, la normal i tres amb +0,25, +0,5 i +0,75 de separació.
- **Tipus de lletra**: «Roboto Mono» (per defecte) o «Source Sans 3». Totes dues van incloses a l’aplicació, de manera que tothom veu exactament el mateix en qualsevol equip. Canvia només la lletra de l’editor i del mode lectura; les exportacions no canvien.
- **Gruix de la lletra**: «Normal» (per defecte) o «Fi». Amb «Fi» el text es veu més lleuger; els títols i la negreta continuen marcats. Canvia només l’editor i el mode lectura; les exportacions no canvien.
- **Mida del text**: A− i A+ canvien només la lletra de l’editor i de la lectura; la icona central torna a la mida original.
- **Desplaçament de màquina d’escriure**: activat per defecte. En escriure (o en avançar amb la fletxa avall), quan la línia arriba aproximadament al 60 % de l’alçada de l’editor comptant des de dalt, el text comença a pujar perquè la línia es quedi allà en lloc de baixar fins a la vora. Si puges amb el cursor, arriba dalt amb normalitat; la roda del ratolí, el clic, la cerca i el mode lectura no es veuen afectats. Desactiva’l si prefereixes que el text només es mogui quan el cursor arriba a la vora.
- **Respectar els salts de línia**: activat per defecte. En el mode lectura i en exportar (PDF, HTML, Word i impressió), cada Intro és un salt de línia i les línies en blanc de més es conserven (fins a 10 seguides): una línia en blanc és la separació normal entre paràgrafs i cada línia en blanc més afegeix una línia buida. No canvia el teu fitxer. Desactivat, se segueix el Markdown estàndard: un sol Intro uneix les línies i les línies en blanc seguides compten com una. El codi, les llistes, les cites i els títols no canvien.
- **Amplada del text** (columna de l’editor): **Reduït** (620 px), **Normal** (780 px, per defecte), **Estès** (960 px) o **Complet** (el 90 % de l’espai al costat de la barra lateral, centrat). La barra lateral s’amaga sola en finestres estretes segons l’amplada triada.
- **Restableix els valors per defecte**: deixa tots els ajustos com vénen de fàbrica.

**El zoom i la mida del text no són el mateix**: el zoom (Ctrl/⌘++, Ctrl/⌘+−) amplia tota l’aplicació, com apropar-se a la pantalla; la mida del text canvia només la lletra de l’editor.

### Baixar el teló

Per a quan t'aixeques un moment (a buscar un cafè, al taulell d'una cafeteria) i no vols que ningú doni un cop d'ull al teu text. **Baixar el teló** cobreix tota la finestra, amb la barra lateral, les pestanyes i la barra d'estat, i deixa només el logo d'Escriptor.

- **Baixar-lo**: Visualitza › Baixar el teló, **Ctrl/⌘+Maj+T** o la icona del teló a la barra d'estat. La primera vegada et demana triar **quatre números**, que escrius dues vegades per evitar errors.
- **Pujar-lo**: fes clic al logo i escriu els quatre números. Si t'equivoques, els cercles tremolen i es buiden; després de tres errors seguits hi ha una pausa de uns segons. **Esc** torna a la pantalla anterior.
- **Canviar els números**: Ajustos › Teló › Canvia… (no cal recordar els anteriors, així que serveix també si els has oblidat).
- **El teu text està a recer**: baixar el teló no tanca res ni atura el desat. Els documents desats continuen autodesant-se i els esborranys, protegint-se. En pujar-lo, tot és com ho havies deixat, amb el cursor al seu lloc. Mentre està baixat, el títol de la finestra tampoc mostra el nom del document.
- **Si oblides els números**: tanca Escriptor i torna a obrir-lo. El teló no es manté en reiniciar, de manera que arrenca sense i el teu text està intacte. Després, a Ajustos › Teló › Canvia…, pots triar-ne uns altres sense necessitar els anteriors.
- **Què és i què no és**: un teló és un vel contra mirades indiscretes (la taula del costat, qui passa per darrere, els nens de casa). Els números serveixen perquè un toc accidental no el pugi. **No és un bloqueig ni xifra els teus fitxers**: qui tingui accés al teu ordinador pot obrir els teus textos amb un altre programa o tancar i reobrir Escriptor. Per protegir-te'n, fes servir el compte amb contrasenya i el bloqueig de pantalla del teu sistema operatiu, o xifra el disc.

## 17. Dreceres de teclat

| Drecera | Acció |
|---|---|
| Ctrl/⌘+N | Document nou |
| Ctrl/⌘+O | Obrir fitxers |
| Ctrl/⌘+S | Desar |
| Ctrl/⌘+Maj+S | Anomena i desa… |
| F2 | Canviar el nom del fitxer |
| Ctrl/⌘+W | Tancar la pestanya |
| Ctrl+AvPàg / Ctrl+RePàg (Mac: Ctrl+Fn+↓ / Ctrl+Fn+↑) | Pestanya següent / anterior |
| Ctrl/⌘+Maj+F | Cercar als documents |
| Ctrl/⌘+F | Cercar al document |
| Ctrl+H (Mac: Opció+⌘+F) | Cercar i reemplaçar al document |
| Ctrl/⌘+\\ o Ctrl/⌘+Maj+B | Mostrar o amagar la barra lateral |
| Ctrl/⌘+, | Obrir els ajustos |
| Ctrl/⌘+B / Ctrl/⌘+I / Ctrl/⌘+K | Negreta / cursiva / enllaç |
| Ctrl/⌘+Maj+E | Mode Revisió |
| Ctrl/⌘+Maj+L | Mode lectura |
| Ctrl/⌘+Maj+T | Baixar el teló |
| Ctrl/⌘+P | Imprimeix |
| F1 | Obrir el manual d'usuari |
| F11 (Mac: Ctrl+⌘+F) | Pantalla completa |
| Ctrl/⌘++ / Ctrl/⌘+− / Ctrl/⌘+0 | Ampliar / reduir / mida real |
| Ctrl/⌘+Z | Desfer |
| Ctrl+Y o Ctrl+Maj+Z (Mac: ⌘+Maj+Z) | Refer |
| Tab / Maj+Tab | Sagnar / treure el sagnat |
| Escape | Cancel·lar un quadre de text, esborrar la cerca, tancar un menú |

## 18. Límits i coses que convé saber

| Tema | Límit |
|---|---|
| Mida d'un fitxer | 20 MB |
| Codificació | Només UTF-8 |
| Fitxers per col·lecció que es mostren | 2000 |
| Resultats del cercador | 300 |
| Mínim per cercar | 2 lletres |
| Amplada de la barra lateral | 200–480 px |
| Etiquetes | Fins a 64 caràcters |
| Extensions que s'obren | `.md`, `.markdown`, `.mdown`, `.txt` |

On desa Escriptor les teves dades d'usuari (col·leccions, sessió, esborranys, preferències):

- **Linux**: `~/.config/Escriptor/`
- **macOS**: `~/Library/Application Support/Escriptor/`

Els teus textos **mai** es desen allà: són on tu els desis.

## 19. Resolució de problemes

**L'AppImage no s'obre.** Comprova que té permís d'execució. Si el sistema demana «FUSE»: instal·la `fuse-libs` (Fedora) o `libfuse2` (Debian/Ubuntu); o executa-la amb `./Escriptor-….AppImage --appimage-extract-and-run`.

**macOS diu que l’aplicació està malmesa.** Si l’has baixada del web oficial, executa al Terminal `xattr -cr /Applications/Escriptor.app` i torna a obrir-la.

**«No està codificat en UTF-8, així que no s'obre per no fer-lo malbé».** El fitxer fa servir una altra codificació (per exemple, Latin-1). Converteix-lo a UTF-8 amb un altre programa i torna'l a obrir.

**«Aquest fitxer ha canviat al disc mentre l'editaves».** Una altra aplicació l'ha modificat. Tria entre **Torna a carregar des del disc** o **Conserva els meus canvis** (secció 5).

**No es troba un fitxer de la col·lecció («no trobat»).** S'ha mogut o s'ha esborrat. Treu-lo de la col·lecció o restaura'l al seu lloc.

**No veig la barra de progrés.** Comprova que: el document porta `#etiqueta@words/N` amb una xifra vàlida (o `@words` sense xifra, i un altre fitxer de la col·lecció declara la xifra); és la **primera** `@words` del document; i l'etiqueta no és dins d'un bloc de codi.

**Un fitxer no suma al total d'una etiqueta.** Ha de portar `#etiqueta@words`, pertànyer a la mateixa col·lecció i estar desat (els documents sense desar compten només per ells mateixos).

**El cercador no troba una cosa que sé que hi és.** Recorda: mínim 2 lletres, `ñ` i `ç` són lletres diferents, i diverses paraules es cerquen com a frase seguida. Cerca a les col·leccions i als documents oberts, no a carpetes que no siguin a cap col·lecció.

## Versió beta

La versió beta és gratuïta i completa, sense clau. Cada versió funciona **sis mesos** des que es publica; les dues darreres setmanes ho indica a la barra d’estat. Quan caduca pots obrir i llegir els documents, però no escriure-hi: baixa la versió més recent. Per comunicar un error o una idea fes servir **Ajuda › Envia comentaris…**, que prepara un correu al teu programa de correu.
