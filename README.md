# PSB Átszúródás – licenclista

A [PSB Átszúródás](https://github.com/kadetibor/01_atszurodas_app) program licencének online része: a kiadó
által aláírt (Ed25519) lista a kiadott licencek lejáratának módosításairól és visszavonásairól. A program induláskor
letölti és a beépített nyilvános kulccsal ellenőrzi; a lista nem hamisítható.

A lista csak a licencek véletlen azonosítóit, lejáratát és visszavonását tartalmazza – nevet, e-mail címet, gép
azonosítót nem. A fájlt a kiadó eszköze (a licenckiadó `licenc_kiadas.py`-ja) írja; kézzel ne módosítsd.
