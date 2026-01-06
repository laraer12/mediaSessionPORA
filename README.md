# Android Media Session 🎵

## 1. Utemeljitev izbire tehnologije in kratek opis
Tehnologijo **Android Media Session** sem izbrala, ker predstavlja uradno in priporočeno rešitev za upravljanje predvajanja medijskih vsebin v Android aplikacijah. Media Session omogoča povezavo med aplikacijo, Android sistemom in zunanjimi kontrolami za predvajanje, kot so zaklenjen zaslon, sistemska obvestila, Bluetooth slušalke in Android Auto.

Uporaba Media Session je ključna pri aplikacijah, ki predvajajo avdio vsebine, saj omogoča pravilno in pričakovano delovanje tudi v primerih, ko aplikacija ni neposredno v ospredju. Android sistem preko Media Session ve, katera aplikacija trenutno predvaja vsebino, in ji lahko pošilja ukaze za predvajanje ali premor.

Tehnologija je primerna za:
- glasbene aplikacije,
- podcast aplikacije,
- avdio vodiče,
- vse aplikacije, ki potrebujejo predvajanje zvoka v ozadju.

Media Session zagotavlja skladnost z Android smernicami in izboljšuje uporabniško izkušnjo, saj uporabniku omogoča nadzor nad predvajanjem tudi brez odprte aplikacije.

---

## Prednosti
- uradna in priporočena rešitev s strani Googla  
- integracija s sistemskimi kontrolami (lock screen, obvestila)  
- podpora za Bluetooth naprave in zunanje kontrole  
- omogoča predvajanje v ozadju  
- izboljšana uporabniška izkušnja  

## Slabosti
- nekoliko kompleksnejša implementacija  
- zahteva uporabo Service-a  
- več začetne kode v primerjavi z osnovnim MediaPlayerjem  

---

## Licenca
Android Media Session je del Android SDK-ja in je izdana pod **Apache License 2.0**.

Licenca omogoča prosto uporabo tehnologije v izobraževalne, osebne in komercialne namene.

---

## Število uporabnikov
Natančnega števila uporabnikov tehnologije Android Media Session ni mogoče določiti, saj gre za sistemski Android API.

Ker je Media Session standardna in priporočena rešitev za predvajanje medijev, se uporablja v večini sodobnih Android aplikacij za glasbo in zvok. Posredno jo uporablja zelo veliko število Android uporabnikov po vsem svetu.

---

## Časovna in prostorska zahtevnost
Android Media Session sama po sebi ne predstavlja večjih časovnih ali prostorskih obremenitev.

- **Časovna zahtevnost:** obdelava ukazov (play, pause, stop) poteka v konstantnem času O(1)
- **Prostorska zahtevnost:** poraba pomnilnika je majhna in je predvsem odvisna od medijske vsebine, ne od same tehnologije

Media Session deluje asinhrono in ne vpliva neposredno na odzivnost uporabniškega vmesnika.

---

## Vzdrževanje tehnologije
Android Media Session razvija in vzdržuje podjetje **Google** kot del Android platforme in Android Jetpack ekosistema.

Tehnologija je aktivno vzdrževana in redno posodobljena skupaj z novimi različicami Android SDK-ja, kar zagotavlja dolgoročno stabilnost in združljivost.

---

## 2. Uporaba v lastnem projektu
V okviru 2. naloge pri vajah sem izdelala Android aplikacijo, namenjeno za pomoč pri organiziranju učenja. Tehnologijo Android Media Session sem uporabila v focus delu aplikacije, kjer imam Pomodoro timer.

V aplikaciji imam:
- inicializacijo Media Session,
- povezavo z MediaPlayerjem,
- upravljanje predvajanja (play / pause),
- obravnavo morebitnih izjem.

---

### Dodajanje odvisnosti
Za uporabo Media Session sem v build.gradle (app) datoteko dodala naslednjo odvisnost:
```gradle
implementation("androidx.media:media:1.7.0")
```

### AndroidManifest
**Dovoljenje:**
Aplikacija uporablja Foreground Service, zato so potrebna ustrezna dovoljenja:
```
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```
**Service:**
Service je definiran kot media playback service:
```
<service
    android:name=".service.FocusService"
    android:exported="false"
    android:foregroundServiceType="mediaPlayback" 
/>
```
### Inicializacija Media Session
Media Session je inicializirana v razredu FocusService. V metodi initMediaSession() ustvarim novo sejo in določim obravnavo sistemskih ukazov:
```
mediaSession = MediaSessionCompat(this, "FocusSession").apply {
    setCallback(object : MediaSessionCompat.Callback() {
        override fun onPlay() = startFocus()
        override fun onPause() = pauseFocus()
        override fun onStop() = stopFocus()
    })
    isActive = true
}
```
Na ta način Android sistem ob pritisku na play, pause ali stop gumbe samodejno kliče ustrezne metode v aplikaciji.

### Upravljanje stanja predvajanja
Stanje Media Session se posodablja z uporabo PlaybackStateCompat, kar omogoča pravilno prikazovanje kontrol v obvestilu in na zaklenjenem zaslonu:
```
updatePlaybackState(PlaybackStateCompat.STATE_PLAYING)
```
oziroma: 
```
updatePlaybackState(PlaybackStateCompat.STATE_PAUSED)
```
### MediaStyle obvestilo
Za prikaz medijskih kontrol uporabljam MediaStyle obvestilo, ki je povezano z Media Session:
```
.setStyle(
    androidx.media.app.NotificationCompat.MediaStyle()
        .setMediaSession(mediaSession.sessionToken)
        .setShowActionsInCompactView(0, 1)
)
```
Gumbi Play/Pause in Stop v obvestilu pošiljajo ukaze nazaj v Media Session z uporabo MediaButtonReceiver.

### Povezava z uporabniškim vmesnikom
Uporabniški vmesnik (FocusFragment) komunicira s Service-om preko Intent akcij, medtem ko se stanje timerja posodablja z uporabo LocalBroadcastManager.

### Prikaz uporabe

https://github.com/user-attachments/assets/f1016b93-0b74-45f9-b57e-606b950c383b

