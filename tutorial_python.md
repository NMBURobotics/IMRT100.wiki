# Kom i gang med Python

I dette kurset skal vi kode i [Python](https://www.python.org/). Python er et populært [skriptprogrammeringsspråk](https://no.wikipedia.org/wiki/Skriptspr%C3%A5k) som brukes mye innen robotikk. Språket er også brukt i de fleste av REALTEKs programmeringskurs, og er å finne på de fleste (alle?) datasalene på NMBU. Du kan også laste ned Python på din egen maskin, det er gratis. Har du Linux eller Mac, har du mest sannsynlig allerede Python installert.

Under følger en guide for å hjelpe deg i gang.

## Hello world!
Åpne IDLE, og velg `file->new`. Et nytt vindu dukker opp. Dette er skriptet ditt. Her skal du kode.

Nå skal vi skrive vårt første program. Programmet skal skrive "Hello world!" til konsollen.
Slik ser programmet ut:

```python
print("Hello world!")
```

Skriv linjen ovenfor i skriptet ditt. print-kommandoen brukes for å skrive til konsoll. Velg `Run->Run Module`. Om du ikke allerede har gjort det, vil du nå bli bedt om å lagre skriptet ditt. Gi skriptet et passende navn, for eksempel `hello_world.py`og trykk `save`. Nå vil programmet kjøre. Om alt går bra, skal teksten `Hello world!` dukke opp i konsollen. Gratulerer, du har nå skrevet ditt første Python-skript!

## Kommentarer
Når du skriver kode, kan det noen ganger være greit å legge til forklarende tekst, eller "kommentarer". I Python ser kommentarer slik ut:

```Python
# Dette er en enkeltlinjekommentar

"""
Dette er
en kommentar som kan gå over flere
linjer
"""
```
Kommentarer ignoreres av tolkingsprogrammet som tolker koden din når du kjører programmet (f.eks trykker `Run Module`). Kjører du eksempelet over, skjer derfor ingenting. Som en hovedregel er det lurt å skrive den faktiske koden så lesbar som mulig, og begrense bruken av kommentarer til et minimum.


## Datatyper, variabler og matte
I python behøver vi ikke å deklarere datatypen til en variabel før vi bruker den. Sriver vi `a=4`, er `a` et heltall. Skriver vi `a=4.0` (eventuelt `a=4.`), er `a` et desimaltall. Skriver vi `a="hurra!"` (eventuelt `a='hurra!'`), er `a` en streng (tekst-variabel). Skriver vi `a=[1,3,5,2]`, er `a` en liste med tall, osv.

Matte kan for eksempel se slik ut:


```python
a = 4
b = 6
c = a+b
print(a, "+", b, "=", c)
```

Her er annet eksempelprogram som printer resultatet av ulike matematiske operasjoner til konsoll
```python
print("5+2=", 5+2)        # Addisjon
print("5-2=", 5-2)        # Subtraksjon
print("5*2=", 5*2)        # Multiplikasjon
print("5/2=", 5/2)        # Divisjon med heltall vil resultere i et heltall i Python2, desimaltall i Python3
print("5.0/2=", 5.0/2)    # Divisjon hvor minst ett tall er et desimaltall, vil resultere i et desimaltall
print("5**2=", 5**2)      # Potens
print("5.//2", 5.//2)     # Divisjon med nedrunning (resulterer i heltall)
print("5. % 2", 5. % 2)   # Modulo (rest etter divisjon)
```

## Input fra bruker
Eksempelet under spør bruker om input via konsoll. Det brukeren skriver, lagres her i variabelen "input_text". Programmet bruker deretter denne variabelen når den lager et svar til brukeren, "output_text". Dette svaret printes så til konsoll.

```python
input_text = input("Please input a funny joke: ")
output_text = input_text + "? ...I don't get it"
print(output_text)
```
input() returnerer en streng, selv om bruker skriver inn tall. Om vi ønsker oss et tall fra bruker, må vi derfor konvertere strengen til et tall. Dette kan vi gjøre med funksjonen `int()` om vi ønsker et heltall, eller `float()` om vi ønsker et desimaltall.

```python
input_number_string = input("Give me a number: ")
input_number = float(input_number_string)
output_number = input_number + 2
print("I added 2 to your number. The result is", output_number)
```
```