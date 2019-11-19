Verkefni 5 Arduino
Verkefni 5 (15%)
Gerðu eftirfarandi e. tutorials á TinkerCad Arduino Projects: Learn Arduino og svaraðu spurningum þar sem það á við.
•	5.1 Pushbutton (Digital Input)
i.	Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?
Enging hringrás.
ii.	Afhverju þarf pinni 2 að vera tengdur við jörð?
til að fá hringrás
iii.	Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.
Breytti í LOW
int buttonState = 0;

void setup()
{
  pinMode(2, INPUT);
  pinMode(13, OUTPUT);
}

void loop()
{
  // read the state of the pushbutton
  buttonState = digitalRead(2);
  // check if pushbutton is pressed. if it is, the
  // button state is HIGH
  if (buttonState == LOW) {
    digitalWrite(13, HIGH);
  } else {
    digitalWrite(13, LOW);
  }
  delay(10); // Delay a little bit to improve simulation performance
}

•	5.2 Potentiometer (Analog Input)
i.	Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
Sem straumbreytir intöku analog signal milli 0V og 5V í tölur milli 0-1023
ii.	Hvað gerist ef við tengjum digital skynjara við analog pinna?
Ljósið er alltaf þá stöðugt
•	5.3 Using the Serial Monitor
i.	Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
Það þýðir byrjar í 9600 ef ég breyti því þá breytis þetta.

•	5.4 Photorestistor (Analog Input)
i.	Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
Tekur tvo saman pin number og value to write á að vera milli 0 til 255

Námsmat og skil
Gefið er fullt fyrir fullnægjandi lausnir, hálft ef ábótavant.
Skilaðu á Innu vefslóð á GitHub Repository Wiki sem inniheldur:
•	tengla á myndbönd sem sýna Arduino, brauðbretti, íhluti og kóða í keyrslu í ofangreindum verkefnum. Inná myndbandi þarf að koma fram nafn og ártal.
•	tengla á kóðaskrár í e. repository)
•	svör við spurningum

