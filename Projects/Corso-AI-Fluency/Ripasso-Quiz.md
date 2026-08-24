# Ripasso per il quiz — AI Fluency: Framework & Foundations

Corso: <https://anthropic.skilljar.com/ai-fluency-framework-foundations>
Sviluppato da Anthropic con i professori **Rick Dakan** (Ringling College of Art and Design) e
**Joseph Feller** (University College Cork).

---

## 1. La definizione (impara questa a memoria)

> **AI Fluency = la capacità di lavorare con i sistemi di AI in modo
> EFFICACE, EFFICIENTE, ETICO e SICURO.**

Quattro aggettivi, sempre quei quattro. Nel quiz è la domanda più probabile in assoluto.

| Aggettivo | Significato |
|---|---|
| **Efficace** (effective) | Ottieni davvero il risultato che volevi |
| **Efficiente** (efficient) | Ci arrivi con uno sforzo ragionevole, senza sprechi |
| **Etico** (ethical) | Rispetti persone, diritti, onestà, trasparenza |
| **Sicuro** (safe) | Non crei danni, proteggi dati e informazioni sensibili |

⚠️ **Trappola classica:** *non* è "veloce", *non* è "economico", *non* è "creativo".

---

## 2. Le tre modalità di interazione uomo–AI

Il framework descrive **tre modalità** (modes / modalities). Nel quiz ti danno uno scenario e
devi riconoscere quale sia.

| Modalità | Cos'è | Esempio |
|---|---|---|
| **Automation** (automazione) | Dai un compito preciso, l'AI lo esegue. Tu comandi, lei fa. | "Traduci questo testo in francese" |
| **Augmentation** (aumentazione) | Tu e l'AI ragionate insieme, come partner di pensiero. Botta e risposta. | "Aiutami a capire quale prezzo mettere: ragioniamoci insieme" |
| **Agency** (agentività) | **Configuri** l'AI perché agisca per conto tuo su compiti futuri che **non supervisionerai uno per uno**. | Crei una skill / un progetto / istruzioni permanenti che lavorano da sole |

🔑 **Il discrimine di Agency** = configurazione + compiti futuri + assenza di supervisione diretta.
Se c'è supervisione passo-passo, non è Agency.

🔑 **Il discrimine di Augmentation** = si pensa *insieme*, non è un semplice "fammi questo".

---

## 3. Le 4 D — le quattro competenze fondamentali

**D**elegation → **D**escription → **D**iscernment → **D**iligence

⚠️ **Trappola importante:** non sono quattro *fasi in sequenza rigida*. Sono **quattro competenze
interconnesse** che si intrecciano di continuo durante il lavoro. Se una risposta dice
"un processo lineare in quattro passi obbligatori", quasi sicuramente è quella sbagliata.

Ognuna delle prime tre ha **tre sotto-componenti**. Ecco lo schema completo:

### 3.1 DELEGATION — decidere *cosa* affidare all'AI

Le decisioni strategiche: cosa faccio io, cosa fa l'AI, cosa facciamo insieme.

| Sotto-componente | Cosa significa |
|---|---|
| **Problem awareness** | Capire davvero *qual è il problema* e qual è l'obiettivo reale, prima ancora di aprire l'AI |
| **Platform awareness** | Conoscere capacità e **limiti** dello strumento che stai usando (cosa sa fare Claude, cosa no) |
| **Task delegation** | Dividere il lavoro: quali pezzi all'AI, quali a te, quali in collaborazione |

💡 Delegation include anche il **decidere di NON usare l'AI**. Quello è già una competenza.

### 3.2 DESCRIPTION — comunicare bene *cosa* vuoi

> Principio guida: **input vago → output vago.**

| Sotto-componente | Cosa descrivi | Domanda che ti fai |
|---|---|---|
| **Product description** | Il **risultato**: formato, lunghezza, tono, struttura, vincoli | *Che cosa deve produrre?* |
| **Process description** | Il **metodo**: i passaggi, l'approccio, "prima fai X poi Y", "ragiona step by step" | *Come deve arrivarci?* |
| **Performance description** | Il **comportamento**: ruolo, stile di interazione, "fammi prima domande", "sii sintetico", "contraddicimi se sbaglio" | *Come deve comportarsi con me?* |

**Esempio che le contiene tutte e tre:**
> "Sei un consulente commerciale svizzero *(performance: ruolo)*. Prima di scrivere, fammi tre
> domande per capire il contesto *(performance: comportamento)*. Poi analizza i dati mese per mese
> e solo dopo trai le conclusioni *(process)*. Alla fine dammi una tabella di massimo 10 righe in
> italiano *(product)*."

### 3.3 DISCERNMENT — valutare con occhio critico

Le tre discernment rispecchiano esattamente le tre description:

| Sotto-componente | Cosa valuti | Esempio di problema che scopri |
|---|---|---|
| **Product discernment** | La **qualità dell'output**: accuratezza, pertinenza, coerenza, appropriatezza | Una data sbagliata, una citazione inventata, un calcolo errato |
| **Process discernment** | Il **ragionamento**: come ci è arrivata | Un salto logico, un passaggio saltato, un'assunzione non dichiarata |
| **Performance discernment** | Il **comportamento**: come si sta comportando nell'interazione | È troppo compiacente, è uscita dal ruolo, è prolissa, non ti sta sfidando |

### 3.4 IL LOOP DESCRIPTION ↔ DISCERNMENT ← *domanda quasi certa*

> **Descrivi → l'AI produce → valuti (discernment) → raffini la descrizione → l'AI rifà → rivaluti...**

Il discernment **rientra direttamente nella description**: ogni giro di valutazione rende più
precisa la richiesta successiva. È qui che la fluency **si accumula**.
È un **ciclo iterativo**, non un colpo solo.

### 3.5 DILIGENCE — essere responsabile

⚠️ La D che si dimentica di più. Ha anch'essa **tre sotto-componenti**:

| Sotto-componente | Quando | Cosa significa |
|---|---|---|
| **Creation diligence** | **Prima** che l'AI generi qualcosa | Sto usando il sistema giusto, con i dati giusti, nel contesto giusto? Posso davvero incollare qui questi dati? |
| **Transparency diligence** | **Durante / quando conta** | Essere onesti sul ruolo che l'AI ha avuto nel lavoro. Dichiararlo quando è rilevante |
| **Deployment diligence** | **Dopo**, quando il lavoro esce | Ti prendi la **piena responsabilità** di ciò che pubblichi. "L'ha scritto l'AI" **non** riduce la tua responsabilità |

🔑 Frase da ricordare: **la responsabilità finale resta sempre umana.**

---

## 4. Come funziona davvero l'AI generativa (le basi tecniche del corso)

- Claude **prevede il testo più plausibile**, non necessariamente quello **vero**.
- È **non deterministica**: la stessa domanda può dare risposte diverse. Non è un bug.
- Può **allucinare**: inventare numeri, date, fonti, citazioni — con tono sicurissimo.
  👉 Per questo si verificano **sempre** numeri, date, nomi e citazioni.
- Non ha memoria fra conversazioni diverse, se non gliela dai tu (contesto, progetti, istruzioni).
- **Il contesto è tutto**: più contesto rilevante dai, meglio lavora.
- **Non è una fonte di verità**: è un collaboratore da verificare.

---

## 5. Anatomia di un buon prompt

**Specifico + Contesto + Ruolo + Formato + Esempio**

| Ingrediente | Perché |
|---|---|
| **Specificità** | Elimina l'ambiguità: "scrivi un'email" → "scrivi un'email di 5 righe a un cliente che ha ritardato il pagamento" |
| **Contesto** | Chi sei, per chi è, cosa è già successo, quali vincoli ci sono |
| **Ruolo** | "Sei un..." orienta il registro e le competenze richiamate |
| **Formato** | Tabella, elenco, lunghezza, lingua, tono |
| **Esempio** | Mostrare un modello di output vale più di dieci righe di spiegazione |

E poi: **itera**. Il primo output è una bozza, non il risultato.

---

## 6. Le trappole più frequenti del quiz

| ❌ Risposta sbagliata che sembra giusta | ✅ La verità del framework |
|---|---|
| "AI Fluency = saper scrivere prompt" | È molto più ampio: delegare, descrivere, valutare, essere responsabili |
| "AI Fluency = saper programmare / competenze tecniche" | No, è **indipendente dalla tecnologia** e non richiede competenze tecniche |
| "Le 4 D sono 4 passi in sequenza" | Sono **competenze interconnesse**, si intrecciano |
| "Verifichi solo se il risultato ti sembra strano" | Verifichi **sempre**, soprattutto fatti, numeri, date, fonti |
| "Se l'AI sbaglia, la colpa è dello strumento" | **Deployment diligence**: la responsabilità di ciò che pubblichi è tua |
| "Agency = l'AI fa un compito al posto tuo" | Quello è **Automation**. Agency = la **configuri** per compiti futuri non supervisionati |
| "Augmentation = l'AI ti aiuta" | Troppo generico: è **pensare insieme**, collaborazione bidirezionale |
| "Il framework vale solo per Claude" | Vale per **qualsiasi** sistema di AI |
| "Trasparenza = dichiarare sempre tutto, ovunque" | Essere onesti **quando conta / quando è rilevante** |
| "Discernment = controllare l'output" | È output **+ processo + comportamento** (3 sotto-componenti) |

---

## 7. Auto-verifica — coprile e rispondi

1. Quali sono i quattro aggettivi nella definizione di AI Fluency?
   → *efficace, efficiente, etico, sicuro*
2. Quali sono le tre modalità di interazione?
   → *Automation, Augmentation, Agency*
3. In quale modalità configuri l'AI per compiti futuri non supervisionati?
   → *Agency*
4. Le tre sotto-componenti di Delegation?
   → *Problem awareness, Platform awareness, Task delegation*
5. Le tre sotto-componenti di Description?
   → *Product, Process, Performance description*
6. Le tre sotto-componenti di Discernment?
   → *Product, Process, Performance discernment*
7. Le tre sotto-componenti di Diligence?
   → *Creation, Transparency, Deployment diligence*
8. Come si chiama il ciclo iterativo fra descrivere e valutare?
   → *il loop Description ↔ Discernment*
9. Chi è responsabile di un output AI pubblicato?
   → *sempre l'essere umano — deployment diligence*
10. "Ragiona passo per passo prima di rispondere" è quale tipo di description?
    → *process description*
11. "Sii conciso e fammi prima due domande" è quale tipo?
    → *performance description*
12. "Dammi una tabella di 5 righe in italiano" è quale tipo?
    → *product description*
13. Accorgersi che l'AI ha inventato una fonte è quale discernment?
    → *product discernment*
14. Accorgersi che ha saltato un passaggio logico?
    → *process discernment*
15. Accorgersi che è troppo compiacente e non ti contraddice mai?
    → *performance discernment*
16. Chiedersi "posso incollare questi dati dei clienti qui?" è quale diligence?
    → *creation diligence*

---

## 8. Strategia durante il quiz

1. **Leggi tutta la domanda**, soprattutto le negazioni: *"Quale NON è..."*, *"Tutte tranne..."*.
2. Se compaiono **product / process / performance**, chiediti: si parla del **risultato**, del
   **metodo** o del **comportamento**?
3. Se è uno **scenario**, chiediti prima: siamo in Automation, Augmentation o Agency?
4. Le risposte **assolute** ("sempre", "mai", "solo") sono spesso sbagliate — tranne quando si
   parla di **responsabilità umana** e di **verificare i fatti**: lì l'assoluto è giusto.
5. La risposta più **completa e sfumata** di solito è quella corretta: il framework è
   sfumato, non dogmatico.
6. Non correre. Se una domanda non è chiara, **incollala a Claude** e fattela spiegare.

---

## 9. Riepilogo lampo (30 secondi prima di iniziare)

```
AI FLUENCY = efficace · efficiente · etico · sicuro

MODALITÀ:  Automation (esegue) · Augmentation (pensiamo insieme) · Agency (configurata per il futuro)

4 D:
  DELEGATION   → Problem · Platform · Task
  DESCRIPTION  → Product · Process · Performance
  DISCERNMENT  → Product · Process · Performance
  DILIGENCE    → Creation · Transparency · Deployment

LOOP: descrivi → valuta → raffina → ripeti
REGOLA D'ORO: la responsabilità finale è sempre umana
```

**In bocca al lupo, Chrystelle! 🍀**
