Welcome to the File-Organizer wiki!

# Scanner Architecture

## Core Algorithm
The application uses Python's standard `os.walk()` algorithm to perform a depth-first search (DFS) traversal over the filesystem tree:

1. **Path Validation**: Verifies directory existence using `os.path.exists()`.
2. **Hidden File Exclusion**: Evaluates string prefixes to skip hidden files (`file.startswith('.')`)[cite: 3].
3. **Extension Parsing**: Extracts the file extension via `os.path.splitext()` and converts it to lowercase[cite: 3].
4. **Category Match**: Matches extensions against pre-defined hash map sets (`CATEGORIES`)[cite: 3].
