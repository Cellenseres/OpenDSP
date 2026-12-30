<p align="center"><img src="docs/logo.png" width="160" alt="OpenDSP"></p>

# OpenDSP

OpenDSP replaces the Nintendo 3DS DSP firmware used by libctru's ndsp.
Link it into your homebrew so users don't need to dump `dspfirm.cdc`.
It was written from scratch and contains no Nintendo firmware code.

## Getting started

With devkitPro and libctru installed:

```sh
make -C library install
```

Add OpenDSP to your Makefile:

```make
LIBS    := -lopendsp -lctru -lm
LIBDIRS := $(PORTLIBS) $(CTRULIB)
```

Include `<opendsp.h>`, use `opendspInit()` instead of `ndspInit()`, and call
`opendspExit()` when you're done. Your other ndsp calls stay the same.
[The guide](docs/GUIDE.md) covers adding it directly to a project.

## Audio and effects

OpenDSP supports 24 voices, PCM8/PCM16, DSP-ADPCM, mono/stereo, looping buffers,
all three interpolation modes, filters, mixing, capture and sleep/wake.
Surround output is currently mixed down to stereo; the rear ratio still works.

Reverb and delay run on the DSP through ndsp's two aux buses. Include
`<opendsp/effects.h>` to configure them. The [guide](docs/GUIDE.md#reverb-and-delay)
has an example, and Sound Lab includes Room, Hall, Plate and Cave presets.

## WAV, AAC, MP3 and Ogg

Use `<opendsp/audio.h>` to stream WAV, AAC, MP3, Ogg Vorbis and Ogg Opus with pause,
looping and WAV/Ogg seeking. It reads and buffers files in the background. See the
[streaming guide](docs/STREAMING.md) and [example](examples/streaming).

AAC-LC uses the DSP by default. ARM11 is available for standalone decoding and
formats outside the DSP's limits. If you only need the decoder, use
`<opendsp/aac.h>`; [AAC.md](docs/AAC.md) covers its API and format limits.

MP3 runs on DSP by default, with ARM11 available explicitly. Both support
MPEG-1 Layer III up to 320 kbit/s. Use `<opendsp/mp3.h>` for raw-frame decoding;
[MP3.md](docs/MP3.md) covers formats and API use.

Vorbis and Opus decode on the DSP for most music, with ARM11 for the rest.
Loop tags (LOOPSTART/LOOPEND) work for both. [OGG.md](docs/OGG.md) covers
formats, backends and loops.

## MSU-1

Emulators and recompilations can hand their MSU-1 registers to OpenDSP with
`<opendsp/msu1.h>`. Packs play as PCM, or as OPUZ or Ogg Opus at about a tenth
of the size, decoded on the DSP. `tools/msu_convert.py` converts a PCM pack.
See [MSU1.md](docs/MSU1.md).

## Sound Lab

[Sound Lab](examples/soundlab) lets you try music, sound effects, WAV/AAC/MP3/Ogg files, MSU-1 packs,
filters and effects. The live monitor shows DSP load and the active decoder. Put your music in
`sdmc:/3ds/opendsp-lab/` and press X in the player to switch decoders.

[CIA and 3DSX downloads](dist/soundlab) are included. You can also build it with
`make -C examples/soundlab` or `make -C examples/soundlab cia`.

Tested on a New Nintendo 3DS with Luma3DS. The library includes the firmware;
see [BUILDING.md](docs/BUILDING.md) if you want to change it.

## Projects using OpenDSP

- [3DSML](https://github.com/ByteOSDev/3DSML)
- [Banjo-Kazooie Recompiled 3D](https://github.com/oneup03/BanjoRecomp3D)
- [Banjo-Tooie 3D](https://github.com/oneup03/Tooie3D)
- [BS Detective Club: The Past That Disappeared in the Snow](https://github.com/oneup03/PastDisappearedInSnow)
- [Cadillacs & Dinosaurs Recomp](https://github.com/Yagami-Murakami/Cadillacs-Dinosaurs-Old3DS)
- [CE-Lite](https://github.com/ponuno/CE-Lite)
- [Chase H.Q. II for 3DS](https://github.com/MercuryUwU/chase-hq-2-3ds)
- [Cloud3DS](https://github.com/venomshine/Cloud3DS)
- [Conker3DSRecomp](https://github.com/Raihwy3/Conker3DSRecomp)
- [CTGP-7 Mod Manager](https://github.com/Team-BrewSearch/CTGP-7-Mod-Manager)
- [DELTARUNE 3DS](https://github.com/LinkTroisUn/DELTARUNE-3DS)
- [Donkey Kong 64: ReKongpiled 3D](https://github.com/oneup03/Donkey-Kong-64-3D)
- [Eyes of Gold](https://github.com/Raihwy3/eyes-of-gold)
- [Goemon 64: Recompiled 3D](https://github.com/oneup03/Goemon64Recomp3D)
- [GothicN3DS](https://github.com/ponuno/GothicN3DS)
- [Metal Slug Native](https://github.com/Yagami-Murakami/MetalSlug-Old3DS)
- [NSA](https://github.com/tinaut1986/NSA)
- [P4PyriteCTR](https://github.com/Raihwy3/P4-Pyrite)
- [reG2-3DS](https://github.com/reG2-project/reG2-3DS)
- [RT64 for 3DS](https://github.com/oneup03/rt64-3ds)
- [Ruggie Lib](https://github.com/3ds-engine/ruggie-lib)
- [SRN3DS](https://github.com/ponuno/SRN3DS)
- [ThieviusCTR](https://github.com/Raihwy3/ThieviusCTR)
- [Touhou 6 for 3DS](https://github.com/Faveing2/th06-3ds-native)
- [Touhou 6 for the 3DS](https://github.com/ItsPoofy/th06-3ds)
- [Twilight Princess 3D](https://github.com/EstebanPdN/twilight-princess-3d)
- [WoW3DS](https://github.com/ponuno/WoW3DS)
- [Yandex Music 3DS](https://github.com/mobik228/yandex-music-3ds)

## License

BSD 2-Clause. Include the copyright notice and license text when distributing OpenDSP.
The bundled Ogg codecs keep their BSD-style licenses; see [third_party](third_party/README.md).
`library/source/ndsp_bounded.c` and `ndsp-internal.h` come from libctru and keep its zlib license.

Made by Cellenseres. Thanks to Gericom for teak-llvm, wwylele for teakra,
and the devkitPro and libctru developers.

OpenDSP is not affiliated with Nintendo.
