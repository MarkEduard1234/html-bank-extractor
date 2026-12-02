# html-bank-extractor
A .html file that extracts Fmod's proprietary .bank packed sound files.

## Supported
- FMOD Studio .bank files and standalone .fsb files that use the FSB5 format
  (FMOD Studio 1.x and 2.x era; I haven't tested every version)
- Codecs: PCM (8/16/24/32/float), IMA ADPCM, GC ADPCM, MP3, Vorbis*

## Not supported
- FSB4 and older (FMOD Ex/Designer stuff)
- Password-locked banks
- Codecs: XMA, CELT, AT9, XWMA, VAG, HEVAG, FADPCM
- No audio banks (.strings.bank) have no audio to extract

## Tested on
- The Forest (if you ask for the audio I'll give it to you don't worry)
- Assetto Corsa

Made by Claude Sonnet 5.5.
