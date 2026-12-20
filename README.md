# reticulum-atak

An ATAK plugin that shows what a Reticulum mesh is doing with your traffic:
whether a message or file arrived, who it is queued for, how far away they are,
what fetching something will cost before you spend it, and whether the
propagation node is holding anything for you.

ATAK already draws the map, the chat and the markers. Over a delay-tolerant
mesh those can be misleading: a message ATAK reports as sent may be waiting
for a path, held at a propagation node, or crossing a LoRa link at a few
hundred bytes a second. This plugin makes that state visible to the person
holding the phone, in short lines they can act on.

## Why this exists

Imperium Softworks builds communications for the moments when the normal ones
fail. Our first focus is the expected major Istanbul earthquake, one of the
most serious urban disaster risks in the world: a 2016 study put the chance of
an M>7.3 earthquake affecting Istanbul within 30 years at about 47% when time
dependence and stress transfer are included, and 35% on a time-independent
model ([Murru et al., 2016](https://pubs.usgs.gov/publication/70174292)). When the
cell networks and the internet go down, search and rescue teams, medical staff
and coordinators still need to find each other, share positions, and know
whether a message got through. This plugin brings a resilient mesh network into
ATAK for that work: civil emergency response, search and rescue and
humanitarian aid, from the street to the hospital.

[Imperium Softworks](https://imperiumsoftworks.com) ·
[Hardware](https://imperiumsoftworks.com/hardware/) ·
[Kurumlar için (Turkish)](https://imperiumsoftworks.com/tr/kurumlar)

## How it relates to its siblings

| | this repository | `urban-tak` | `microReticulum_Firmware` | `columba` |
| --- | --- | --- | --- | --- |
| Answers | *did it arrive, who is it queued for, how far, what will it cost* | *where can I walk, what is this address* | *how does it travel* | *the phone's Reticulum node* |
| Reticulum | **the whole subject** | must never depend on it | the implementation | the implementation |
| Ships as | signed APK, sideloaded into ATAK | signed APK | flashed firmware | APK |

The split is deliberate: `urban-tak` stays useful on any transport by never
depending on Reticulum, and the firmware repository shares no toolchain with an
Android plugin. The wire formats are the contract between repositories, pinned
by shared fixtures, not a reason to merge them.

## Status

Scaffolding. See `docs/Roadmap.md` for the order of work and
`docs/OpenDecisions.md` for what has to be settled before code.

## Building

Against the downloaded ATAK-CIV SDK, without TAK's artifact server
(`docs/Setup.md` covers the SDK and why). Copy `local.properties.example` to
`local.properties`, point it at the Android SDK and the ATAK-CIV SDK, then:

```
./gradlew assembleCivDebug     # the bench build, signed with the SDK's development key
./gradlew assembleCivRelease   # what TAK.gov's third-party pipeline builds
```

Both build here and both are signed with the SDK's development key, so both
load only in the developer ATAK that ships with the SDK. The local release
build is a check that the release configuration compiles and passes TAK's lint;
it is obfuscated against the development ATAK, not the store one (the
downloaded SDK has no store ProGuard mapping). The release that ships is the
pipeline's build.
`adb install -r app/build/outputs/apk/civ/debug/*.apk`, then load it from
ATAK's plugin list.

## Contributing

**One rule applies from the start:** nothing operational goes in this
repository. No real coordinates, callsigns, team details, node or destination
hashes, identities, keys or passphrases -- not in code, tests, fixtures, commit
messages or issue text. It handles identity and reachability, so it is held to
a stricter standard than a map plugin: **it may name the concepts, never the
fleet.** Test data is synthetic.

## Permitted use

This plugin works with [Reticulum](https://reticulum.network) and LXMF: today
through Columba's bound service, and in the planned standalone build by
bundling them (`docs/Standalone.md`). Both are under the Reticulum License,
which says:

> - The Software shall not be used in any kind of system which includes amongst
>   its functions the ability to purposefully do harm to human beings.
>
> - The Software shall not be used, directly or indirectly, in the creation of
>   an artificial intelligence, machine learning or language model training
>   dataset, including but not limited to any use that contributes to the
>   training or development of such a model or algorithm.

We build this plugin for civil and humanitarian use, in keeping with those
terms. Its own licence is not yet chosen (below); when it is, it will carry
them.

## Licence

Not yet chosen. See `docs/OpenDecisions.md`.
