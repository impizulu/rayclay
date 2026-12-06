# The media profile's upstream decoders (vendored; two carry RayClay patches)

RayClay's media profile is one static archive, `librayclay_mediaprofile.a`, built by the profile's own
`CMakeLists.txt` (beside these files) from the upstream files here and RayClay's own bridges. A program links it
beside the header; one that opens no media file and loads no image links none of it (each bridge's table is reached
only through the address the public macro passes from the caller's translation unit). Every upstream file RayClay
vendors is upstream's, byte for byte, but `dr_flac.h` and `stb_vorbis.c`, which carry the fixes `RAYCLAY-PATCHES.txt`
lists, each marked "RayClay patch N" at its site in the file. A release pastes the audio decoders and libwebp into
rayclay.h with comments removed (below), so no marker survives there: each site is found by the file and function its
entry names. `RAYCLAY-PATCHES.txt` also says how RayClay builds them otherwise unedited. libvpx's generated
configuration and RayClay's renames of its names are the other exceptions (below).

| upstream | version | where | license | used for |
|---|---|---|---|---|
| dr_mp3, https://github.com/mackron/dr_libs | 0.7.4 (tag `mp3-0.7.4`) | `dr_mp3.h` | Unlicense OR MIT-0 (`LICENSES/dr_libs-LICENSE.txt`) | MP3, Linux's player |
| dr_flac, https://github.com/mackron/dr_libs | 0.13.4 (tag `flac-0.13.4`) | `dr_flac.h` | Unlicense OR MIT-0 (`LICENSES/dr_libs-LICENSE.txt`) | FLAC, Linux's player |
| stb_vorbis, https://github.com/nothings/stb | 1.22 | `stb_vorbis.c` | MIT OR Unlicense (`LICENSES/stb-LICENSE.txt`) | Ogg Vorbis, Linux's player |
| libwebp, https://chromium.googlesource.com/webm/libwebp | 1.6.0 (tag `v1.6.0`) | `libwebp/` (decoder + demux) | BSD-3-Clause + patent grant (`libwebp/COPYING`, `libwebp/PATENTS`) | WebP, still and animated, on Windows, Linux, Android and the web |
| libvpx, https://chromium.googlesource.com/webm/libvpx | 1.17.0 (tag `v1.17.0`) | `libvpx/` (VP8 + VP9 decoders) | BSD-3-Clause + patent grant (`libvpx/LICENSE`, `libvpx/PATENTS`) | VP8 and VP9 video, Linux's player |
| nestegg, https://github.com/mozilla/nestegg | master `767aab25013a` (2026-09-16) | `nestegg/` (demuxer) | ISC (`nestegg/LICENSE`) | WebM, Linux's player |
| libopus, https://opus-codec.org (https://github.com/xiph/opus) | 1.6.1 (tag `v1.6.1`) | `opus/` (decoder, float) | BSD-3-Clause + royalty-free patent licenses (`opus/COPYING`, `opus/LICENSE_PLEASE_READ.txt`) | Opus in WebM, Linux's player |

- **Download URLs, commits and per-file pins:** `PINS` (TOML). dr_mp3, dr_flac and stb_vorbis are each one file at a
  pinned commit; libwebp is the 87 files of the signed release tarball
  https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-1.6.0.tar.gz (sha256
  `e4ab7009bf0629fd11982d4c2aa83964cf244cffba7347ecd39019a9e38c4564`, signed by the WebP release signing key
  `6B0E 6B70 976D E303 EDF2  F601 F9C3 D6BD B823 2B5D`) that upstream's own build compiles into libwebpdecoder and
  libwebpdemux, less the MIPS sources, at their upstream paths under `libwebp/`.
- **libvpx** is the 177 files of tag `v1.17.0` (commit `6df3ec34557879fff673706f4a1d9fbd0f3a6f0e`) that its
  decoder-only build compiles and reaches, at their upstream paths under `libvpx/`, with the six headers upstream's
  `configure` generated for a portable C build (threads on, frames up to 8192 a side; the options are in `PINS`),
  so nothing is configured or assembled here. RayClay's `rc_mp_vpx_names.h`, beside the bridge, renames every
  libvpx global into `rci_media_vpx_lib_`, so a program's own libvpx never meets the profile's.
- **nestegg** is its demuxer and header at a pinned commit, under `nestegg/`; **libopus** is the 116 sources and
  headers of Xiph's release tarball https://downloads.xiph.org/releases/opus/opus-1.6.1.tar.gz (sha256
  `6ffcb593207be92584df15b32466ed64bbec99109f007c82205f0194572411a1`, as Xiph's `SHA256SUMS.txt` lists it) that its
  multistream decoder links, floating point, under `opus/`, with its COPYING, AUTHORS and LICENSE_PLEASE_READ.txt.
- **Apple hosts link none of libwebp:** ImageIO decodes WebP there, inside RayClay's library.
- **In a release, rayclay.h carries the audio decoders and libwebp:** dr_mp3, dr_flac, stb_vorbis and nestegg's
  demuxer and header are pasted, comments removed, into the audio bridge, which rayclay.h holds as its media part;
  libwebp's 51 sources and 33 headers, with the WebP bridge after them, are its WebP part. The profile's
  `CMakeLists.txt` compiles each part from it. Each of those files is pinned `in_header` in PINS: a release ships no
  copy of it here (libwebp's COPYING, PATENTS and AUTHORS do ship, under `libwebp/`), so the list below leaves it out.
- **In a release, libopus and libvpx ship as generated units:** `opus/rayclay_libopus.c` is libopus's 66 sources
  with the headers they read in one translation unit, and `libvpx/rayclay_libvpx_vp8.c`,
  `libvpx/rayclay_libvpx_vp9.c` and `libvpx/rayclay_libvpx_vp9_common_data.c` are libvpx's 71 (VP8; VP9 with the
  code both decoders share; VP9's tables alone), each file's text in the order the profile's `CMakeLists.txt`
  compiles them one object each, comments removed, the renames first; the profile's `CMakeLists.txt` compiles the
  units. Each file they carry is pinned `in_unit` in PINS and has no copy here, so the list below leaves it out (the
  units, generated, are not in it either). The public headers the audio bridge includes (`opus/include/opus*.h`,
  `libvpx/vpx/*.h`, `libvpx/vpx_version.h`) and both libraries' notices do ship as files.
- **Checkable here:** `shasum -a 256 -c` holds every file to the list below, which matches each file's `sha256` in
  PINS (PINS also records its `size`); PINS lists every upstream file of `libwebp/`, `libvpx/`, `nestegg/` and `opus/`,
  and both anchors name the profile's TAG.

The sha256 of every shipped file (`shasum -a 256 -c` reads this list from this directory):

<!-- sha256 of every shipped file -->
```
f251be89fd442bd9d701360730aea163cc8e2076ff03528f59267dc2c4f8b60a  libwebp/AUTHORS
5aec868f669e384a22372a4e8a1a6cd7d44c64cd451f960ca69cc170d1e13acf  libwebp/COPYING
cc3273e0694ea5896145e0677699b53471b03ea43021ddc50e7923fbb9f5023c  libwebp/PATENTS
8a98b560e5314713550e6d3ba2d8acf3ef54dfc870fc448bef08a7c57648a0bd  libvpx/AUTHORS
8267348d5af1262c11d1a08de2f5afc77457755f1ac658627dd9acf71011d615  libvpx/LICENSE
cc3273e0694ea5896145e0677699b53471b03ea43021ddc50e7923fbb9f5023c  libvpx/PATENTS
8bd4f03ef5771d7f08b103733f09bd5fdb665c0b1a0f039a5ca1b9c4fbd0bdb8  libvpx/vpx/vp8.h
f3d98bda5d043879b8e37f01ee2fcfe9419461367a277c34eaef7811680f4021  libvpx/vpx/vp8dx.h
713a1a1a82968c084f5aab4e7026891001e67b98af420ca3896c7fbdcb0c1890  libvpx/vpx/vpx_codec.h
aa784c3f27af14aa7a9e4d14386aee523eb3e50f957194e5c690bb83855eff43  libvpx/vpx/vpx_decoder.h
edc0bc4626e4c93e668a9d1ed6c58316df905c2187384480d58f47c44acfcb22  libvpx/vpx/vpx_frame_buffer.h
64266026294553542b6a894d1aa339dc6348aec87465cea48e6eb4043e067aae  libvpx/vpx/vpx_image.h
531c1ea958f1ad7e29cc95dd7bb1dc7ee4b2cde00c099883f05924e2e5930eb1  libvpx/vpx/vpx_integer.h
d4b08cdef471aef5fd45879607fb590713c588e854cfb24cb9002219de2d79ce  libvpx/vpx_version.h
505ee8e018326f36bb4070f69c6eb3caa6079b8fb796cd53a8d1bb168337e5ae  nestegg/LICENSE
f9fd849e652219ce98e008303370b352d37663d0ffb27b8dc514ad93c9c7438b  opus/AUTHORS
01e1167d54a096d123cf6dfbbeb19587278845c6481d2d66d545669846079551  opus/COPYING
7efb4989e0cd1b256229bdf2f09300c5d14e35db0e7476bfb87fac243498273d  opus/LICENSE_PLEASE_READ.txt
036f6a6e83a20e943505743e113e90d6278cbe8240f7d5bb90b3f86261e783e3  opus/include/opus.h
bbd4d4e3ba99f6982b1c8d8f5541814ad77d8e8babf3cc788cf23d517b2ca9d6  opus/include/opus_defines.h
fd99c4594b4b57e406e9cab45a777895dd1b4c8de067088aa54ed7ae100b13f0  opus/include/opus_multistream.h
19cb301ea1eedbcbdbb5049363de061893bf11c20e505a657b69ce6ffa5b11fa  opus/include/opus_types.h
dd1c647e6f767f8ff4b2dfae0fed314726600a01e0cf1ef556afddd5fa96ff15  LICENSES/dr_libs-LICENSE.txt
bebfe904b14301657e4e5d655c811d51fd31b97c455b9cc2d8600d6bac6cff63  LICENSES/stb-LICENSE.txt
```
<!-- end of the sha256 list -->
