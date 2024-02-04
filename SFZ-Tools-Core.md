## Background
They are a variety of tools/scripts for the SFZ format [sfzformat.com](https://sfzformat.com/software/tools/). They perform functions such as:

### SFZ format
- Read SFZ files
- Syntax highlighting, linting and parsing (show errors line by line)
- Opcode validation vs a spec (ARIA, Cakewalk etc)
- Convert to structured data formats (xml, json etc)
- Convert to sampler formats (Bitwig, Kontakt, HISE, SF2 etc)
- Generate SFZ files from audio files

### Audio files
- Read folder/path/pattern
- Convert to other audio formats (wav/flac/ogg)
- Detect audio attributes properties
- Remove silence and correct tuning
- Transposing, equalizing and filtering
- Detect round robins and pitch
- Loop editing/points
- Organize and rename files

### Midi files
- Input midi file + sfz instrument to play/render audio file

## Problem
Scripts are written in different languages with different versions of dependencies, they have to be installed separately, they don't contain tests, they are hard to reuse in other programs and have varying licenses. Users have to try out different scripts and sometimes end up coding their own to get what they want. Developers have to convert these scripts or rewrite the logic to use in their own apps/tools. The result is that it is harder for users and developers to adopt the SFZ format.

## Proposed solution
A library of reusable SFZ tool functions written in a single-language (to begin with), with full tests and an open license. Provide a guide for users and developers to easily download, run and reuse the scripts. This project is an attempt to do this. I am gradually rewriting scripts into JavaScript modules which are exported and can be imported into any NodeJS or browser web app. Publish versioned package to npm package manager for any developer to use.

This library enables other projects to be possible such as:

* [sfz-web-player](https://github.com/kmturley/sfz-web-player) - Load/play sfz instruments in the browser
* [sfz-website](https://github.com/kmturley/sfz-website) - Live code editors/examples
* [sfz-tools-cli](https://github.com/kmturley/sfz-tools-cli) - Command line tools for audio developers