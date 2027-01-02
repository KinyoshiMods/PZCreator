# Changelog

## 0.9.249

- Security update: the 3D model library Assimp is now 6.0.5 (was 5.4.3, which has known CVEs).
- 3D models are read by a separate process with a time and memory limit, so a bad file cannot crash PZCreator.
- When you pick a model file, five cleanup options are shown beside the files.
- Updated the interface and code-editor libraries (FlatLaf 3.8.1, RSyntaxTextArea 4.2.1, AutoComplete 4.0.0).

- Model files are checked before they are read. A file that is not a real .fbx, .glb or .x is refused.

## 0.9.248

- First public beta.
