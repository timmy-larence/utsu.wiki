# Assumptions

## Traditional UTAU voicebanks

A 'voicebank' folder in the file system is defined as a folder containing an 'oto.ini' file and a 'character.txt' file. The 'character.txt' file contains information about the UTAUloid represented by the voicebank, including a full name, the filename of a portrait image (to be displayed as quick identification in UTAU), and optionally the author's name and the path to a sample for the voicebank, which will be played when "sample" is clicked. (if this is absent, a random audio file will be chosen).

A character.txt file can also contain any number of other attributes and free text passages describing the character in detail. It is probably for that reason they are not editable from within UTAU. Additionally there may be a 'readme.txt' file containing a text block to be displayed as the description of the voicebank.

Additionally a voicebank can have a 'pitch.map' file, describing a set of prefixes and suffixes (I don't know what they are for, that needs clarification).

The 'oto.ini' file is a line record format containing a record for each lyric syllable defined by the voicebank. These lines contain the name of a wave file located in the same folder as the oto.ini file, along with delimiting parameters, eg 
offset/cutoff, consonant end or preutterance/overlap.

A voicebank folder can contain subfolders which are treated as subcategories of the top-level voicebank. These contain an 'oto.ini' file themselves.

## New UTSU specification (to be confirmed by official developers)

Instead of the multilayered 'oto.ini' file structure, UTSU proposes the 'oto_ini.txt' format (what's with that name?) placed at the root of a voicebank, containing all defined syllables of all subcategories. The format is analogous to the 'oto.ini' files, syllables from subcategories are listed with the subfolder name preceding. Unlike 'oto.ini', the file starts with an encoding marker determining the file's charset.

Instead of the 'pitch.map' file format, UTSU proposes a 'pitchmap' file (with no extension even on Windows smh) which is identical except for an encoding marker in the first line.

# Concept for loading Voicebanks

## Selecting voicebanks for a song/for editing

The file dialog is highly unoptimized for the use case of someone creating many USTs with different UTAUloids. Starting in the home directory and having to navigate to the respective voicebank every time is unproportionally time-consuming.

As an alternative, UTSU could provide a list of known voicebanks, like UTAU does. This list could be defined in a hypothetical configuration file, and edited in the global settings, analogous to UTAU. While UTAU, however, supports only the selection of exact voicebank positions, and banks placed in the dedicated default folders, UTSU should also allow managing user-defined folders of that sort.

For that purpose, after the application starts, UTSU would begin to 'discover' the file structure of these user-defined folders, along with hardcoded default locations. All discovered voicebanks have their name loaded into memory for later reference. When the user is asked to select a voicebank for whatever purpose, a taylored prompt with quick access to these default voicebanks could be used.

Using a tree view, it would also be possible to allow the user to organize their installed voicebanks personally, which could greatly improve workflow by, for example, grouping voicebanks by certain qualities unknown to the developers.

## Loading a voicebank into memory

UTSU can currently load all metadata (except samples from the 'character.txt' file and prefixes from the pitch map) into memory for use. It will do so only once during the whole runtime of the program. This becomes a problem when the voicebank is changed from outside UTSU, since the in-memory representation won't be changed or reloaded.

The easiest solution would be simply reloading the entire data every time a voicebank is in use, e.g. when the user opens it for editing. A more convoluted, but vore versatile approach would be to place an observer at the voicebank's directory, to be alerted when files change. Large parts of the data could then be cached and replaced only when the files change.