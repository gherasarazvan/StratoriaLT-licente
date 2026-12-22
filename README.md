# StratoriaLT – fișiere publice

Fișierele pe care pluginul StratoriaLT le citește de pe internet. Toate sunt semnate cu cheia emitentului, iar pluginul refuză orice fișier modificat.

- `versiune2.txt`: ultima versiune publicată (comanda ACTUALIZARE / ACT, din 1.17.0), cu adresa și amprenta SHA-256 a setup-ului.
- `versiune.txt`: același lucru pentru versiunile mai vechi de 1.17.0, semnat cu cheia veche.
- `StratoriaLT-Setup-<versiune>.exe`: setup-urile la care trimit cele două fișiere și câteva versiuni de rezervă. Cele mai vechi rămân în istoricul depozitului.
- `revocari.txt`: lista licențelor retrase (verificată o dată pe zi).
