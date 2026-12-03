# Podclip

Podclip is a free, open-source Premiere Pro extension that makes a rough
multicamera cut of a podcast, with no monthly subscription. It reads each
speaker's microphone track, works out who is talking, and switches to the camera
angle you assigned to that speaker. Every edit goes into a duplicate of your
sequence, so the original is left alone.

Videos must be shot with multi-track audio in mind: one microphone track per
speaker. Podclip cannot separate voices that share a track.

I feel good about calling this version of Podclip stable, for now. But note, I
have my hands in a lot of baskets and staying on top of this project may mean
new releases are slower than you'd want. With agents all of this is possible but
it's certainly not my full-time gig. Please submit a well-articulated issue
that's documented and repeatable and I can come up with a fix.

## Install

You need Adobe Premiere Pro 2022 or newer on macOS. Windows is not supported.

1. Download the `.pkg` from the
   [latest release](https://github.com/treydoe1/podclip-plugin/releases/latest).
2. Open it and follow the macOS installer prompts.
3. Restart Premiere and open **Window → Extensions → Podclip**.

The package includes FFmpeg and FFprobe for both Apple silicon and Intel, so
there is nothing else to install. The extension is signed, so Premiere loads it
without any developer settings.

## Use

1. Put each speaker's microphone on its own audio track and each camera on its
   own video track.
2. Open Podclip and set **Voice lanes** and **Video angles** to match.
3. Under **Speakers shown**, mark which speakers appear in each video angle.
4. Adjust the thresholds and timing if needed.
5. Select **Scan Timeline** and confirm Podclip found the tracks you expect.
6. Select **Build Speaker Cut**.

Podclip analyzes the source media with FFmpeg, duplicates the sequence, opens
the duplicate, and cuts there. It razors the stacked video tracks and enables
the chosen camera in each segment.

The settings are a voice threshold (overall or per lane), reaction delay,
minimum shot length, speaker lead-in, and how often to use group shots.

## How it picks a shot

Podclip decides from audio levels and your routing alone. It does not read a
transcript to work out who should be on screen.

- If one microphone is over its threshold, Podclip cuts to that speaker's angle.
- If several are over, a microphone at least 6 dB louder than the others wins.
  Otherwise Podclip treats the speakers as overlapping and looks for an angle
  tagged with exactly that group, then for the smallest angle that includes all
  of them.
- If no angle covers the group, Podclip uses the loudest speaker's own angle. If
  that speaker has none, it holds the current shot.
- With **Group shots** set to Off, overlapping speech holds the current shot.
- Silence holds the current shot. The timing settings keep short noises and gaps
  in the waveform from causing a cut.

For example, if A1 and A2 are equally loud and V3 is tagged for both speakers,
Podclip cuts to V3. If no angle is tagged for both, it cuts to the louder
speaker's own angle, or stays on the previous angle if there isn't one.

Podclip stops before touching the project in two cases:

- An expected audio or video track is missing. It stops before duplicating the
  sequence.
- The analysis finds only one camera state. It writes no edits and asks you to
  check thresholds, microphone isolation, and track setup.

## What it doesn't do

- Transcript-aware edits.
- A preview before it writes the cut.
- Saved presets.
- Premiere multicam source sequences as output.

## Compatibility

| Component | Status |
| --- | --- |
| Adobe Premiere Pro | Manifest permits 2022 and newer; Scan Timeline and Build Speaker Cut tested on 27.0.0 (Premiere Pro 2027) |
| macOS | Tested on macOS 27.2 on Apple silicon |
| Intel Macs | Bundled Intel runtime verified under Rosetta; native Premiere test pending |
| Windows | Not supported |

The signed 0.1.13 extension, installed to the system CEP extensions folder,
loaded and completed Scan Timeline and Build Speaker Cut in Premiere Pro 27.0.0
on macOS 27.2 with CEP `PlayerDebugMode` disabled. Earlier, the same build
loaded in Premiere Pro 26.5.2 on macOS 26.6.2. Premiere Pro 27.0.0 is the
current Premiere release as of November 2026.

Podclip is built on Adobe's legacy CEP extension platform and uses Premiere's
undocumented QE DOM for razor cuts. It checks that the QE razor exists before
duplicating a sequence, but that check does not prove the edits behave correctly
in every Premiere release. On a Premiere version not listed above, run the whole
scan and cut on a disposable project first.

Adobe's [CEP transition schedule](https://blog.developer.adobe.com/en/publish/2026/09/investing-in-the-future-of-creative-cloud-extensibility-uxp-comes-to-our-flagship-applications)
sets December 2028 for CEP to be disabled by default in Premiere. Podclip will
need to move to UXP to keep working after that. UXP has no direct replacement
for this panel's Node and QE usage, so that is a separate migration.

## Uninstall

Quit Premiere and remove the installed copy:

```bash
sudo rm -rf "/Library/Application Support/Adobe/CEP/extensions/com.podclip.panel"
```

## Run from source

Clone the repository:

```bash
git clone https://github.com/treydoe1/podclip-plugin.git
cd podclip-plugin
```

Allow Premiere to load an unsigned extension. The CSXS version depends on the
Premiere release, so set versions 11 through 14:

```bash
for version in 11 12 13 14; do
  defaults write "com.adobe.CSXS.${version}" PlayerDebugMode 1
done
```

Link the checkout into your user CEP extensions folder:

```bash
mkdir -p "$HOME/Library/Application Support/Adobe/CEP/extensions"
ln -s "$(pwd)" "$HOME/Library/Application Support/Adobe/CEP/extensions/com.podclip.panel"
```

Restart Premiere, then open **Window → Extensions → Podclip**.

Premiere 26.3 and 27.0 use CSXS 12. If Podclip appears in the Extensions menu
but opens blank, check `~/Library/Logs/CSXS/CEP12-PPRO.log` for
`invalidSignature` and verify that
`defaults read com.adobe.CSXS.12 PlayerDebugMode` returns `1`. Restart Premiere
after changing the setting.

`PlayerDebugMode` lets any unsigned CEP extension load for your user account, so
leave it on only while you are testing development builds.

To remove the development copy, quit Premiere and delete the symlink:

```bash
rm "$HOME/Library/Application Support/Adobe/CEP/extensions/com.podclip.panel"
```

You can also delete the `PlayerDebugMode` values you set, unless another
unsigned CEP panel still needs them. They are shared by all CEP panels.

## Development

Run the local checks:

```bash
./scripts/check.sh
```

They cover the shell scripts, the CEP manifest, the panel JavaScript,
ExtendScript syntax compatibility, and the cut-decision logic.

Before each release, run Scan Timeline and Build Speaker Cut on a disposable
project, and install the package on a clean macOS user account, in every
Premiere version the release claims to support.

### Build a signed installer

```bash
SIGN_ZXP=1 \
ZXPSIGNCMD=/absolute/path/to/ZXPSignCmd \
ZXP_CERT=/absolute/path/to/certificate.p12 \
ZXP_CERT_PASSWORD='certificate-password' \
APP_SIGN_IDENTITY='Developer ID Application: Your Name (TEAMID)' \
INSTALLER_SIGN_IDENTITY='Developer ID Installer: Your Name (TEAMID)' \
./scripts/build-installer-pkg.sh
```

The package is written to `dist/`. It installs the signed extension, with both
FFmpeg architectures, into
`/Library/Application Support/Adobe/CEP/extensions/com.podclip.panel` and keeps
the signature intact. The build fails unless the CEP extension and its bundled
executables are signed. Notarize the package before distributing it.

### Project layout

```text
CSXS/                 CEP manifest
client/               Panel UI, analyzer, and cut-decision logic
host/                 Premiere ExtendScript bridge
installer/scripts/    macOS package lifecycle scripts
scripts/              Build, signing, and validation scripts
tests/                Node-based checks
```

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Report
security issues privately, as described in [SECURITY.md](SECURITY.md).

[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) covers third-party software and
trademarks. [PROVENANCE.md](PROVENANCE.md) is the project's
independent-development statement.

## License

Podclip is available under the [MIT License](LICENSE). The bundled FFmpeg
binaries remain under the FFmpeg project's LGPL terms, described in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
