1. MP3 Tag Reader and Editor (ID3v2)

A C-based command-line application that inspects and edits **ID3v2 metadata tags** inside MP3 audio files. The program parses binary file headers and tag frames to display track information (Title, Artist, Album, Year, Content Type, and Comments) and safely updates tag fields without corrupting the underlying audio stream.

2. Features
* ID3v2 Tag Viewing (-v): Reads and displays key metadata frames (TIT2, TPE1, TALB, TYER, TCON, COMM) in a structured terminal output.
* In-Place / Rebuilt Tag Editing (-e): Modifies existing metadata frames using field-specific flags while recalculating frame sizes and preserving remaining audio frames intact.
* Header & Version Validation: Verifies the ID3 file signature and ID3v2 version bytes before parsing or modifying data.
* Modular Design: Separates CLI argument validation, tag viewing, and tag editing into dedicated .c and .h modules.

3. Project Structure
   
-> main.c       # Entry point; validates CLI flags (-v, -e, --help) and file extensions
-> view.c       # Reads ID3v2 header and parses metadata frames for display
-> view.h       # Function declarations and TagInfo structures for viewing
-> edit.c       # Rewrites target ID3v2 frames with updated text and frame sizes
-> edit.h       # Function declarations and TagEdit structures for editing
-> sample.mp3   # Sample MP3 file with ID3v2 tags for testing
