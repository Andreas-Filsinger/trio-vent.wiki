Diese Seite beschreibt die technischen Details eines Raumluft-Steuerung-Systems für ein Mikroappartment. Es steuert 3 Lüfter-Motoren: "Frischluft", "Abluft Bad" und "Abluft Küche". Ein Feuchte-Sensor im Bad wird dabei berücksichtigt. Die Steuerung kann über Home-Assistant erfolgen. Die Logik läuft aber auf einem Raspberry Pi Zero. Das System (Name <b>vent</b>) ist über MQTT steuerbar und überwachbar. Ein kleines Display mit 4 Tasten ist im Mikro-Appartment angebracht zur alltäglichen Bedienung. 



# Komponenten

* 3x Ventilatormotoren für DN110 Lüftungsrohre
* 2x [[https://www.kemo-electronic.de/de/Wandler-Regler/Regler/Module/M240-Leistungsregler-230-V-AC-10-A-Multifunktion.php | "Kemo M240"]] Motorcontroller 
* Raspberry Pi Zero 2W 
** 2x PWM Signalerzeugung für die Ventilator Motoren
* Steckernetzteil 6 V an 5 Volt Relais mit Schließerkontakt 250V/4A Schaltleistung
* Shelly 1 Gen4 (Doppelfunktion)
** Kontakt SW(itch): Sensor für den Lichtschalter Bad
** Kontakt O(utput): Relais für den Küchenlüfter
* Shelly H&T Gen3 im Bad
* Raspberry Pi 5, 4 GB
* WAVESHARE e-Paper 2.7" Hat für Raspberry Pi
* Raspberry Pi 400 für Home Assistant

## Shelly 1 Mini Gen4

Vorsicht bei der Beschaltung: Wenn man den "SW" Eingang per MQTT oder Web-API auslesen will: An einem geschalteten "L" mit einem Verbraucher (in meinem Fall ein WC-Licht) wird der Eingang ("SW" = Input (0)) immer 1 (bzw. True) anzeigen, obwohl der Lichtschalter AUS ist!! 
An "SW" liegen ca. 60 Volt an, so eine Art Messspannung die ohne weiteres ein LED Leuchtmittel zum Blinken bringen kann. Ist also ein Verbraucher von "SW" nach "N" geschaltet, so ergibt Input(0) EIN zurück, egal wie der Schalter steht.
Der Shelly 1 wünscht sich exklusiv einen Schalter zwischen "L" und "SW". Verbaut man den Shelly in der Dose des Schalters ist dies kein Problem, im Bereich des Verbrauchers (Deckenlicht z.B.) ist die Plazierung des Shelly nicht ohne ein Relais möglich. Dieses zusätzliche Bauteil kann auch beim Verbraucher eingebaut werden (z.B. Wandlüfter) und liefert für den Shelly das richtige Potential.
Die Spule des Relais verbindet man mit N und dem geschalteten L also parallel zum Verbraucher, der Schließkontakt wird zwischen "L" und "SW" des Shelly angeschlossen.

[[https://github.com/Andreas-Filsinger/trio-vent/blob/main/wiki/Shelly-1-Input(0)-is-on.png]]



# Fähigkeiten

* frei programmierbare Drehzahlregelung von Lüfter "Bad" und "Zuluft", "Küche" ist immer 100%
* Bad Lüfter
** Anlaufverzögerung: Zeit einstellbar
** Abschaltverzögerung: Zeit einstellbar (3 Zeitdauern, normal, länger, lang)
** Aufenthaltsdauer im Bad messbar (über Betriebsdauer des Lichts), somit Abhängig davon "Abschaltverzögerung" einstellbar
** Selbsttätiges Einschalten der Lüftung bei "hoher Luftfeuchte"
** Selbsttätiges Einschalten zeitgesteuert mit Messung der bisherigen 24h-Laufzeit, somit 3 Min. / Tag Zwangslüftung sichergestellt
* Zuluft
** Stärke Regelbar 0% .. 100%
** Partymodus 100% Bad, 100% Küche, 100% Zuluft

noch nicht programmiert:

* Zuluft
** Programmierbar Tagvolumen Nachtvolumen
* Küche Lüfter
** Timeout Einstellbar z.B. nach 35 Min


# Setup

## Raspberry Pi Zero 2W

 apt install python3-paho-mqtt python3-json5 rgpiod
 (im Moment: lieber Bookworm verwenden, ev. geht Hardware PWM nicht, da ich pigpiod nicht installieren kann)

<code>
#
# trio-vent
#

[Unit]
Description=trio-vent 3 Motor Controller
After=network-online.target

[Service]
SyslogIdentifier=trio-vent
ExecStart=python /root/trio-vent.py
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
</code>


## piz2w

<code>
 # /boot/firmware/config.txt
 
 dtoverlay=pwm-2chan
</code>



=== pi5x00 ===

https://www.waveshare.com/wiki/2.7inch_e-Paper_HAT_Manual#Working_With_Raspberry_Pi

== Raspberry Pi 5 ==
=== Setup ===

 apt install python3-paho-mqtt python3-json5 rgpiod

=== Display ===

 apt install fonts-noto-core fonts-material*

 fc-list

 FreeMonoBoldOblique.ttf

 #
 # Symbole
 #

== Power ==

 mqtt:
 - sensor:
    device:
      identifiers:
      - 01K86H4AGN8GWHVPKFCQS2N3B0
      name: Power Meter
    name: null
    qos: 0.0
    state_topic: shellypmminig3-84fce638c62c/status/pm1:0
    unique_id: 01K86H4AGN8GWHVPKFCQS2N3B0_157d838fb92145c4bd638922d560b2f1
    value_template: ' { { value_json.aenergy.total  } } '

== Feuchtigkeit ==

* Ich schaffe es nicht den Sensor im Home-Assistant anzuzeigen
* Im Home Assistant eigenen MQTT Broker ist der Wert drin, aber ich kann den Wert einfach hinzufügen
* Scheiß Home Assistant 

 # Topic
 shellyhtg3-543204567354/status/humidity:0
  
 # Wert
 {"id": 0,"rh":61.0}
 
 # für Home Assistant
 value_template: ' { { value_json.rh  } } '

== Raspberry Pi Zero 2 W ==

* take over control to the LED

 echo none | sudo tee /sys/class/leds/ACT/trigger
 echo 0 | sudo tee /sys/class/leds/ACT/brightness

== pwm.py ==

 # apt install pigpio python3-paho-mqtt python3-json5

 #
 # KEMO M240
 #  PWM Spannung: 3 V bis 24 V
 #  PWM Frequenz: 100 Hz bis 10 kHz
 #
 # Raspberry Pi Zero
 #  PWM0 Pin 18 xor 12, 3,3 V 1 kHz
 #  PWM1 Pin 13 xor 19, 3,3 V 1 kHz
 #
 
 import pigpio
 import time
 import random
 
 PWM_GPIO = 18
 PWM_FREQUENCY = 1000
 
 random.seed()
 pi = pigpio.pi()
 
 #
 # Start Motor Full Speed for 4 Seconds
 #
 ret_code = pi.hardware_PWM(PWM_GPIO, PWM_FREQUENCY, 1000000)
 print(ret_code)
 time.sleep(4)
 
 # print(pi.get_PWM_range(PWM_GPIO))
 # print(pi.get_PWM_real_range(PWM_GPIO)) 
 
 while True:
 
  #pi.set_PWM_dutycycle(PWM_GPIO, 0)
  percent = random.randint(0,100)
  print("set motor to ", percent, " %")
  pi.hardware_PWM(PWM_GPIO, PWM_FREQUENCY, percent * 10000)
  time.sleep(15)

== Diagnose ==

 journalctl -r -u trio-vent

== Meilensteine ==

 <b>11.11.2025</b> Testbetrieb, nun im github
 <b>10.11.2025</b> Shelly 1 "SW" Problem erkannt und gelöst
 <b>24.10.2025</b> Powermeter als MQTT Value auf einem Dashboard läuft
 <b>10.10.2025</b> MQTT.subscribe auf Shelly Wert "Humidity" läuft
 <b>09.10.2025</b> zeitgleiches PWM0 und PWM1 mit Erfolg getestet

