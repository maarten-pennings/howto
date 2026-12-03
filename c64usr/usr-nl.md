[![MCC](https://github.com/maarten-pennings/C64howto/blob/main/MCC/mcc240x160.png)](https://github.com/maarten-pennings/C64howto/tree/main/MCC#overview)

Maarten Pennings MCC#08


# DEEK() met USR()

In dit artikel gaan we `USR(X)` gebruiken om `DEEK()` te implementeren.
De functie `DEEK()` is een "Double Peek": `DEEK(ADDR)` levert `PEEK(ADDR)+256*PEEK(ADDR+1)`. 
Maar het doel van dit artikel is niet `DEEK()`, het doel is om `USR()` te begrijpen.


## Introductie

Commodore BASIC heeft twee manieren om vanuit BASIC een 
machine code sub-routine aan te roepen: `SYS <adres>` en `USR( <expressie> )`.


### SYS <adres>

De eerste manier om een machine code sub-routine 
aan te roepen, `SYS`, is een soort `GOTO`.

De uitvoering van het commando `SYS <adres>` betekent dat de BASIC 
interpreter stopt met uitvoering van het BASIC programma.
In plaats daarvan verplaatst executie naar de machine code routine
op `<adres>`. De CPU (6510) voert die instructie na instructie uit,
totdat er een `RTS` instructie uitgevoerd wordt. Die zorgt ervoor dat 
de BASIC interpreter weer opstart waar hij gebleven was:
het BASIC statement na de `SYS <adres>`.


### USR( <expressie> )

De tweede manier om een machine code sub-routine 
aan te roepen, `USR()`, is een functie aanroep.

We kunnen een argument meegeven (een float) en we krijgen een 
waarde terug (ook een float). Dit is een beetje beperkt qua signatuur, 
maar voor de rest gedraagt deze functie zich als iedere BASIC functie.

Het volgende voorbeeld is gekunsteld, maar laat wel zien wat er 
technisch mogelijk is: `PRINT USR(1)+USR(2+USR(3))`.

Je vraagt ​​je wellicht af welke machine code routine wordt aangeroepen; 
naar welk adres er gesprongen wordt. Het antwoord is: er wordt 
gesprongen naar het adres dat op locaties 785 en 786 ($311 en $312) staat. 
Deze vector heeft de (interne) naam `USRADD`, voor _USR() address_.

Standaard wijst deze vector naar een routine die de melding 
`?ILLEGAL QUANTITY  ERROR` afdrukt. We moeten het adres van onze eigen 
routine in deze vector `POKE`-n voordat we `USR()` aanroepen.


## Achtergrond

We beginnen met een achtergrond analyse.


### De BASIC ALU

De 6510 CPU die in de Commodore 64 zit heeft een ALU (_Arithmetic and Logic Unit_)
om te rekenen. Er is ook een accumulator (het A register) die vaak een input voor 
een ALU operatie levert, en die vaak het resultaat van de ALU operatie weer opslaat.
De 6510 heeft veel instructies voor ALU en accumulator. `LDA #33` laadt een getal (33) in 
de accumulator, `ADC #44` telt een getal (44) op bij de accumulator.

Commodore BASIC moet expressies evalueren en heeft daarvoor ook een accumulator en een ALU.
Maar deze zijn in software geïmplementeerd en op een hoger niveau. 
Waar de 6510 op 8 bits _integers_ werkt, werkt BASIC op 48 bits _floats_.
De BASIC floating point accumulator (FAC) staat op adres $61-$66 (97-102).

Waar de 6510 instructies heeft, heeft BASIC subroutines.
Zo staat op adres $E26B de `SIN` routine: de waarde in de FAC wordt als argument van `SIN`
gebruikt, nadat de sinus is uitgerekend komt het resultaat weer in de FAC. 
Op $B867 staat een floating point `FADD` en op $BA28 een floating point `FMULT`.

Voor de goede orde: C64 BASIC heeft _geen_ integer ALU.
Een integer (variabele) wordt eerst omgezet naar een float, 
waarna de berekening in het float-domein wordt uitgevoerd, 
om vervolgens weer te worden geconverteerd naar een integer. 


### Architectuur van USR()

De `USR()` functie werkt als volgt.

- We moeten een routine in machine code schrijven, en plaatsen in een vrij stuk RAM,
  bijvoorbeeld op $C000 (49152).
- We moeten de `USRADD` vector (op adres 785/786) vullen met het start adres van de machine code
  (bijvoorbeeld $C0 en $00; in decimaal en low byte eerst is dat 0 en 192).
- Als `USR( <expressie> )` wordt aangeroepen zal de BASIC interpreter eerste de floating 
  point `<expressie>` evalueren en het resultaat in de FAC ($61-$66, 97-102) plaatsen.
- Daarna wordt gesprongen naar de machine code routine waar `USRADD` naar wijst.
- Die routine wordt geacht eerst de FAC te inspecteren daarna een berekening te doen,
  en het (floating point) resultaat achter te laten in de FAC.
- Als de machine code beëindigd (`RTS` instructie), dan neemt de BASIC interpreter het weer over.
  Die gebruikt de waarde in de FAC als het eindresultaat van `USR( <expressie> )`.
  
Het onderstaande programma heeft een "lege" routine (alleen `RTS`/96).
Omdat de routine "niks doet", zal de BASIC interpreter het argument in de FAC als resultaat terug zien.  

```
POKE 49152,96
POKE 786,192:POKE 785,0
PRINT USR(3); USR(-17.45); 1+USR(2*3)
 3 -17.45 7
```


### Bestaande BASIC routines

We hoeven niet alles zelf te coderen voor de `DEEK` routine, 
we kunnen gebruik maken van bestaande BASIC routines.

- Op adres $B7F7 (`GETADR`) staat een routine die de floating point waarde in de FAC 
  converteert naar een twee-byte integer waarde. De integer wordt opgeslagen op locaties
  $0014 (low byte) en $0015 (high byte) - deze locatie wordt wel POKER genoemd 
  (PEEK, POKE, WAIT, en SYS gebruiken deze locatie als een pointer naar het doel adres).
  
-  Op adres $B391 (`GIVAYF`) staat een routine die het omgekeerde doet:
   de integer in registers A en Y wordt in de FAC gezet; A is de high byte en Y de low byte.
   
- Op adres (`FADD`) staat een routine die een float optelt bij de FAC. De float die 
  opgeteld wordt staat op adres A (low byte) en Y( high byte).


### Assemblers

Er zijn verschillende manieren om tot de machine code te komen.

- Met een tabel van alle 6510 instructies (https://www.masswerk.at/6502/6502_instruction_set.html) 
  en klad papier - dit is mijn methode uit 1985.
- Met een assembler op de C64 zelf, bijvoorbeeld TMP, Turbo Macro Pro (https://turbo.style64.org).
  Als je ook nog een REU en een disk drive hebt, een goede methode.
- Met een assembler op het web (https://www.masswerk.at/6502/assembler.html) en bijvoorbeeld 
  een BASIC loader generator (https://www.masswerk.at/6502/bytes2basic.html).
- Met een cross assembler op PC, bijvoorbeeld `sudo apt-get install 64tass` op WSL
  (Windows Subsystem for Linux). Net als de vorige methode, luxe, maar een beetje vals spelen.


## Het programma

Na alle theorie gaan we nu `DEEK()` implementeren met `USR()`.

De aanroeper geeft een expressie mee: `USR( <expressie> )`. 
De expressie evalueert tot een waarde, zeg _a_.
Een `PEEK` zou de byte op adres `a` opleveren.
Maar `DEEK()` levert de _vector_ op, die op _a_ en _a+1_ staat.

De berekende _a_ halen we uit de FAC. 
Het is een _float_, die moeten we eerst converteren naar integer.
De vector op locatie _a_ en _a+1_ is een integer, 
die moeten we weer converteren naar float en in de FAC plaatsen. 


### Eerste poging

We gebruiken de _masswerk assembler_ voor onze routine.
We plaatsen de routine op $C000 (49152).
   
```asm
POKER    = $14  ; a.k.a. LINNUM
GETADR   = $B7F7; INT(FAC) to MEM[POKER]
GIVAYF   = $B391; A/Y to FAC
FAC      = $61  ; floating point accumulator (6 bytes)
ADDMEM   = $B867; FAC = FAC + MEM[Y/A]

.ORG $C000

; FAC converted to integer and stored in POKER
JSR GETADR

; Dereference POKER to get high byte in X
LDY #1
LDA (POKER),Y
TAX
; Dereference POKER to get low byte in Y
DEY
LDA (POKER),Y
TAY

TXA
; low byte in Y, high byte in A; to FAC
JSR GIVAYF

RTS
```

Met de _masswerk loader generator_ maken we een BASIC programma (regels 300 en verder).
We voegen regel 110 toe om de USR vector te initialiseren naar adres 49152.
Regels 200 en 210 bevatten vier tests voor onze `USR()` routine.

```basic
100 GOSUB 300
110 POKE 786,192:POKE 785,0
120 :
200 PRINT USR(43);USR(45)
210 PRINT USR(785);USR(785)+65536
220 END
230 :
300 FOR A=49152 TO 49168:READ B:POKE A,B:NEXT:RETURN
310 DATA 32,247,183,160,1,177,20,170
320 DATA 136,177,20,168,138,32,145,179
330 DATA 96
```

Als we runnen is de eerste `PRINT` zoals verdacht.
Adres 43 en 44 bevatten `TXTTAB`, een pointer naar het begin van het BASIC programma (2049).
Adres 45 en 46 bevatten `VARTAB`, een pointer naar het eind van het BASIC programma (2260), en het begin van de variabelen.

```text
 2049  2260
-16384  49152
```

De tweede `PRINT` laat een probleem zien.
Op adres 785 en 786 staat $00 en $C0, dus $C000.
Het probleem is dat `GIVAYF` de integer $C000 in A en Y als _signed_ interpreteert (-16384) en niet als _unsigned_ (49152).
De BASIC functie `FRE()` heeft hetzelfde probleem in BASIC:
`FRE(0)` levert -26627 op in plaats van 38909.
Regel 220 laat zien dat als we 65536 optellen bij een negatieve _signed_ integer, 
we de juiste waarde krijgen voor de _unsigned_ representatie.


### Tweede poging

We zagen dat we 65536 bij de FAC moeten optellen als hij negatief is.
Het opslag formaat van floats in de FAC (6 bytes) is net iets anders als voor variabelen (5 bytes).
Een van de verschillen is dat het 6e byte van de FAC het teken bevat;
0 voor plus en 255 voor min.

Als FAC[5] nul is, is de FAC niet negatief en hoeven we er geen 65536 bij op te tellen.
In het andere geval, moeten we A en Y vullen met het adres van een geheugen locatie waar 
een float 65536 staat, en dan de routine `ADDMEM` aanroepen.

We voegen onderstaand fragment toe aan het programma van de eerste poging.

```asm
; If FAC>=0 we're done
LDA FAC+5 ; Load sign
BEQ DONE

; FAC<0 so add 65536 to FAC
LDA #<N65536
LDY #>N65536
JSR ADDMEM

DONE:
; Return FAC
RTS

; 65536 encoded as float
N65536 .BYTE 145,0,0,0,0,0
```

Het float format heeft als eerste byte de exponent, opgehoogd met 129. 
Merk op, 65536 is 1 × 2^16, dus de exponent bytes is 129+16=145.
De eerste 1 van de binaire representatie van de mantisse wordt weggelaten in het float format.
Dus de mantisse (4 bytes) bestaat uitsluitend uit nullen. 
Het laatste byte bevat het teken, "plus" is ook 0.
Zo komen we op 145,0,0,0,0,0 voor constante `N65536`.

```basic
100 GOSUB 300
110 POKE 786,192:POKE 785,0
120 :
200 PRINT USR(43);USR(45)
210 PRINT USR(785)
220 END
230:
300 FOR A=49152 TO 49185:READ B:POKE A,B:NEXT:RETURN
310 DATA 32,247,183,160,1,177,20,170
320 DATA 136,177,20,168,138,32,145,179
330 DATA 165,102,240,7,169,28,160,192
340 DATA 32,103,184,96,145,0,0,0
350 DATA 0,0
```

We zien dat `USR(785)` nu wel een goed resultaat oplevert.

```text
 2049  2313
 49152
```


## Ten slotte 

We zagen hoe de `USR()` functie samenwerkt met de BASIC floating point accumulator (de FAC).
Voor de moeilijkere conversies (float naar integer of terug) kunnen we standaard BASIC routines kunnen gebruiken.
BASIC werkt hoofdzakelijk met floats, maar er zijn integer routines. 
Die werken met _signed_ integers, en daarom geeft bijvoorbeeld `FRE(0)` ook een negatief resultaat.

Dit artikel is een verkorte Nederlandse versie van een Engels artikel.
Dat bevat meer details, source files en bijvoorbeeld een klein uitstapje naar Turbo Macro Pro, een assembler op de C64 zelf.
Het bevat ook een analyse van de velden (exponent, mantisse, teken) van een floating point format.

[https://github.com/maarten-pennings/howto/tree/main/c64usr](https://github.com/maarten-pennings/howto/tree/main/c64usr)

(end)


