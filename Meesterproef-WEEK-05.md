**🕛 13-05-2024 t/m 17-05-2024**

## Taken per dag 

| Dag  | Taken |
| ------------- | ------------- |
| MAANDAG 13/04| Retrospective  |
| DINSDAG 14/04  | Eigen Project |
| WOENSDAG 15/04  | Clean project opzetten |
| DONDERDAG 16/04  | Eigen Project |
| VRIJDAG 17/04  | Data structure aangepast |

## Week Planning

<img width="1381" alt="Screenshot 2024-05-23 at 11 17 42" src="https://github.com/mcphendriks/wogo/assets/106346778/8d45727e-1b1e-423c-9af9-d6e293b42f9d">


# Analyseren 🔎
📅 13-05-2024


## Retrospective Sprint 1 & Sprint 2 

**Wat ging goed?** 
* De taken waren duidelijk verdeeld onder teamleden. Regelmatig updates geven aan elkaar en elke week het projectboard doornemen.
* Iedereen is productief en reageert snel in de chat.
* Iedereen is op de teamwerkdagen aanwezig.
* Iedereen is behulpzaam en niemand veroordeelt elkaar. 
* Algemeen goed gevoel van tevredenheid over het project en enthousiasme voor de resterende sprints.


**Wat ging niet goed?**
* Toegang tot Contentful duurde langer dan verwacht, hoewel voor de rest wel overal toegang voor is.
* Het projectboard was eerst niet duidelijk, maar werd overzichtelijker na gezamenlijke doorloop en wekelijkse taakbesprekingen.
* Er werden niet veel pull-requests gedaan, waardoor het moeilijk was om de voortgang van te traceren(Michelle)


**Welke successen hebben we deze periode behaald?**


Taken in de eerste sprint zijn afgerond:

<img width="500" alt="Screenshot 2024-05-14 at 11 20 26" src="https://github.com/mcphendriks/wogo/assets/106346778/a731b342-2adb-46f4-82c2-c9606e2f5487">

<img width="1472" alt="Screenshot 2024-05-14 at 11 22 51" src="https://github.com/mcphendriks/wogo/assets/106346778/e24124ef-a43f-4b43-9bf7-1ddf8ded79f3">


Taken tweede sprint:

<img width="600" alt="Screenshot 2024-05-14 at 11 39 43" src="https://github.com/mcphendriks/wogo/assets/106346778/d7972fda-0da3-4f67-82ae-9fa3f1d7e74a">

<img width="1212" alt="Screenshot 2024-05-14 at 10 47 00" src="https://github.com/mcphendriks/wogo/assets/106346778/43354b7f-b76d-454a-b489-f78a328fbf9e">

Bovenstaande taken zijn afgerond, maar de andere taken worden meegenomen naar Sprint 3: 


Taken Sanne:
- Detail pagina bouwen
- Design aanpassen na review

Taken Trisjan:
- About pagina bouwen 

Taken Michelle:
- ⁠Bouwen work with us pagina
- ⁠Contact formulier (plan intake)
- Design About page
- Aanpassingen review opdrachtgever. 


**Welke lessen kunnen we trekken uit zowel onze successen als mislukkingen?**
Michelle: Het inschatten van taken was niet reëel, waardoor er meer taken opstapelden dan verwacht en sommige taken vertraging opliepen.
Trisjan: Het ontbreken van benodigde data verhinderde voortgang; in de toekomst zou dit eerder aangekaart moeten worden door Trisjan.


**Hoe kunnen we deze lessen toepassen in toekomstige projecten?**

- Betere taakinschattingen en voortdurende evaluatie van benodigdheden en voortgang om vertragingen te voorkomen.
- Regelmatig controleren of alle benodigde middelen beschikbaar zijn voor het starten van taken.
- Implementeren van meer gestructureerde check-ins voor taakvoortgang.
Overwegen van het gebruik van een nieuw tool voor projectmanagement dat beter geschikt is voor onze behoeften.

**Zijn er zorgen over de werkdruk of de teamdynamiek?**

Werkdruk is een aandachtspunt, vooral iedereen zich overweldigd voelen door de hoeveelheid werk.

**Hoe kunnen we elkaar beter ondersteunen?**

Meer onderlinge hulp en mogelijk het toewijzen van mentors voor degenen die nieuw zijn met bepaalde taken of tools en door dagelijkse laten weten welke taken er zijn afgerond voor die dag. 
 
## Bouwfase ⚙️
📅 15-04-2024

### Rebase naar een clean sveltekit project met slugs

[Commit Justus](https://github.com/fdnd-agency/wogo/commit/325667d75288d39866a71acdfc8d6495fbea3825) 

In Contentful is het maar mogelijk om 20 modellen aan te maken, vandaar wat we niet voor elke pagina een model kunnen aanmaken. In overleg met Justus gekeken naar een oplossing hiervoor. We hebben 1 model aangemaakt genaamd "pages" en pages kan voor elke pagina gebruikt worden, dit ziet er ongeveer zo uit in contentful. 

Wij hebben met Justus gezeten over de opbouw van het project. We hebben samen met Justus voor gezorgd dat de codebase netter is door een [slug] map toe te voegen. Alle pagina's die we maken komen in de folder "pages" en de data van de pages wordt ingeladen in de server file van de slug.

<img width="1069" alt="Screenshot 2024-05-23 at 11 33 59" src="https://github.com/mcphendriks/wogo/assets/106346778/f25c0fcb-5581-4da2-b53e-40f179ff8f1f">


<img width="345" alt="Screenshot 2024-05-23 at 11 30 31" src="https://github.com/mcphendriks/wogo/assets/106346778/f183280b-88de-4559-ade5-376e5a38ed37">



