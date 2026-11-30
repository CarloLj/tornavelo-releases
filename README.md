# Tornavelo

**An indoor cycling game. Pedal your smart trainer, and the hills on screen push back.**

![Two cyclists drafting on a park road in Tornavelo](img/draft.jpg)

[Download](https://github.com/CarloLj/tornavelo-releases/releases) · [Website](https://www.tornavelo.com) · [itch.io](https://crllj.itch.io/tornavelo) · [Español](#español)

Tornavelo was called Momentum. It is in open beta. It is free to play, with no subscription and no account.

## What it does

- **Climbs you feel.** The gradient of the road sets your trainer's resistance, and you choose the virtual gear.
- **Drafting.** Tuck in behind another rider and air drag drops by up to 22%.
- **Riders with your physics.** Five riders set by your FTP share the road. You hear each one coming.
- **Workouts.** Build your own block by block, or take the 20-minute FTP test. On a compatible trainer, ERG mode sets the power.
- **Online rides.** Host a session on your own computer and ride with friends.
- **A ghost of your best ride** to chase.
- **Your rides are yours.** They are saved as TCX in your Documents folder. Uploading to Strava is up to you.

| | |
|---|---|
| ![First-person view with the bike computer on the handlebars](img/cockpit.jpg) | ![A rider passing under the finish arch](img/finish.jpg) |

## Worlds

- **New York:** park roads, climbs and city, built from a GPS route.
- **Alpe d'Huez:** the climb.

## What you need

| | |
|---|---|
| Computer | Windows 10 or 11, 64-bit, with Bluetooth LE for the trainer |
| Trainer | Built around the Wahoo KICKR CORE. Other trainers are not confirmed yet |
| No trainer? | Explore with a gamepad or keyboard |
| Languages | English and Spanish |

A Mac beta (0.4.2) is available on [itch.io](https://crllj.itch.io/tornavelo). Releases here are for Windows.

## Install on Windows

1. Download the `.zip` of the latest version from [Releases](https://github.com/CarloLj/tornavelo-releases/releases).
2. Right-click it and choose **Extract All**. Do not run the game from inside the zip.
3. Open the folder and run `Tornavelo.exe`. Keep all the files together.

The beta is not signed, so Windows may show "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**.

To check your download, compare it with the SHA-256 shown in its release:

```powershell
Get-FileHash .\Tornavelo-0.4.2-win64.zip -Algorithm SHA256
```

## Keyboard

| Key | Action |
|---|---|
| `W` | Pedal |
| `Q` / `E` | Shift down / up |
| `←` / `→` | Move across the road |
| `C` | Change camera |
| `Esc` | Menu |

## Ride online

One person hosts and the others join.

1. Host: **Online → Create**, pick a world, then **Host LAN** or **Host Online**.
2. Friends: **Online → Join**, paste the host's address, then **Connect**.

On the same network, use the host's local IP. Over the internet, the host needs a tunnel (such as playit.gg) to UDP port 7777.

## Problems and ideas

[Open an issue](https://github.com/CarloLj/tornavelo-releases/issues) with your Tornavelo version, your Windows version, your trainer and what happened.

This repository holds only the downloads and their documentation, not the source code.

---

## Español

**Un juego de ciclismo indoor. Pedalea en tu rodillo y siente en las piernas las subidas de la pantalla.**

Tornavelo antes se llamaba Momentum. Está en beta abierta. Es gratis, sin suscripción y sin cuenta.

- **Subidas que se sienten.** La pendiente controla la resistencia del rodillo y tú eliges el cambio virtual.
- **Rebufo.** A rueda de otro ciclista, la resistencia del aire baja hasta un 22 %.
- **Cinco ciclistas** ajustados a tu FTP, con la misma física que tú.
- **Entrenamientos** por bloques, test de FTP de 20 minutos y modo ERG en rodillos compatibles.
- **Salidas online** con amigos, desde tu propia computadora.
- **Tus salidas son tuyas.** Se guardan en TCX en tu carpeta Documentos.

**Instalar en Windows:** descarga el `.zip` desde [Releases](https://github.com/CarloLj/tornavelo-releases/releases), elige **Extraer todo** y abre `Tornavelo.exe`. La beta no está firmada: si Windows avisa, elige **Más información** y **Ejecutar de todas formas**.

**Requisitos:** Windows 10 u 11 de 64 bits, con Bluetooth LE para el rodillo. Está diseñado en torno al Wahoo KICKR CORE; otros modelos aún no están confirmados. Sin rodillo puedes usar mando o teclado. La beta para Mac (0.4.2) está en [itch.io](https://crllj.itch.io/tornavelo).

---

## Credits

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

Sounds from Freesound, trimmed and looped: [chain-bike-wheel](https://freesound.org/s/171023/) by Eelke (CC BY 4.0), [396174](https://freesound.org/s/396174/) (CC BY 4.0), [415083](https://freesound.org/s/415083/) (CC BY 4.0), [434612](https://freesound.org/s/434612/) (CC BY 3.0), [702737](https://freesound.org/s/702737/) (CC BY-NC 4.0), [327543](https://freesound.org/s/327543/) (CC BY-NC 3.0), [495462](https://freesound.org/s/495462/) (CC BY-NC 4.0).

Wahoo, KICKR and Strava are trademarks of their owners, who are not affiliated with Tornavelo.